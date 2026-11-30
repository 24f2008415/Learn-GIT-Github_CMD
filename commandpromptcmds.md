# The Senior Developer's Windows CLI & Command Prompt Playbook

> A field guide for debugging production crashes, network bottlenecks, locked files, path conflicts, and system telemetry directly from the Windows Command Prompt (CMD) without installing third-party tools.

---

## Table of Contents
1. [Process & Port Triage (The "Port in Use" Fix)](#1-process--port-triage)
2. [Binary Resolution & PATH Diagnostics](#2-binary-resolution--path-diagnostics)
3. [Native Grep, Search & File Comparison](#3-native-grep-search--file-comparison)
4. [Filesystem Quirks: Junctions & Path Limit Bypasses](#4-filesystem-quirks-junctions--path-limit-bypasses)
5. [The Swiss Army Knife Built-in Utilities](#5-the-swiss-army-knife-built-in-utilities)
6. [Networking, DNS & API Diagnostics](#6-networking-dns--api-diagnostics)
7. [Windows Services & System Telemetry](#7-windows-services--system-telemetry)
8. [Shell Productivity: Aliases & Command Chaining](#8-shell-productivity-aliases--command-chaining)
9. [Senior Developer Quick-Reference Matrix](#9-senior-developer-quick-reference-matrix)

---

## 1. Process & Port Triage

When local servers (Node.js, FastAPI, Spring Boot, Docker) fail with `EADDRINUSE: address already in use :::8080`, this workflow resolves it in seconds.

### Step 1: Find the Process ID (PID) Holding the Port
```cmd
netstat -ano | findstr :8080
```
* **Explanation**: 
  * `-a`: Displays all active connections and listening ports.
  * `-n`: Displays addresses and port numbers numerically (prevents slow DNS lookups).
  * `-o`: Displays the owning Process ID (PID) associated with each connection.
* **Output Sample**:
  ```text
  TCP    0.0.0.0:8080           0.0.0.0:0              LISTENING       14820
  TCP    [::]:8080              [::]:0                 LISTENING       14820
  ```
  *(Here, `14820` is the culprit PID).*

### Step 2: Identify What Executable That PID Belongs To
```cmd
tasklist /FI "PID eq 14820"
```
* **Explanation**: Filters the running task table specifically for that PID. Reveals whether it is an orphaned `node.exe`, zombie `python.exe`, or a background service like IIS.

### Step 3: Forcefully Terminate the Process and Its Child Tree
```cmd
taskkill /PID 14820 /F /T
```
* **Explanation**:
  * `/F`: Forcefully terminates the process (ignores unresponsive prompts).
  * `/T`: Tree termination. Kills the target process **and any child processes** it spawned.

> [!TIP]
> **Senior One-Liner Port Nuker:**
> Automatically extract the PID and kill whatever is listening on port 8080 in one single line:
> ```cmd
> for /f "tokens=5" %a in ('netstat -aon ^| findstr :8080') do taskkill /f /pid %a
> ```

---

## 2. Binary Resolution & PATH Diagnostics

When typing `python`, `node`, or `git` runs the wrong version or fails with `'command' is not recognized`, junior devs open System GUI settings. Seniors debug the shell resolution order directly.

### Locate Every Matching Executable in PATH
```cmd
where python
where node
where git
```
* **What it does**: Windows equivalent of Linux `which -a`.
* **Why it matters**: Windows executes the **first** path found in your `%PATH%`. If Python 3.10 appears before Python 3.12, typing `python` will always execute 3.10.

### Inspect Environment Variables
```cmd
# Print full system PATH
set PATH

# Inspect specific variable
set JAVA_HOME
```

### Set Environment Variables Correctly
* **Session Only** (lost when terminal closes):
  ```cmd
  set PORT=5000
  ```
* **Permanent User Environment Variable** (persists across reboots):
  ```cmd
  setx PORT "5000"
  ```
* **Permanent System-Wide Environment Variable** (requires Admin CMD):
  ```cmd
  setx PORT "5000" /M
  ```

---

## 3. Native Grep, Search & File Comparison

### Search for Code/Strings Recursively (`findstr` = Windows Native `grep`)
```cmd
findstr /S /I /N "topological_sort" *.py
```
* **Flags**:
  * `/S`: Search the current directory and all subdirectories recursively.
  * `/I`: Case-insensitive search.
  * `/N`: Print line numbers where matches occur.
* **Complex regex example**:
  ```cmd
  findstr /R /C:"def [a-zA-Z_]*(" *.py
  ```

### Locate Files Matching Wildcards Recursively
```cmd
where /R . *.log
where /R C:\Projects *.env
```
* **What it does**: Instantly walks folder trees and outputs full paths of matching files.

### Compare Two Files for Differences (`fc` = File Compare)
```cmd
fc /N file1.py file2.py
```
* **Flags**:
  * `/N`: Displays line numbers showing exact line differences.
  * `/B`: Binary comparison (useful for validating compiled binary blobs or images).

---

## 4. Filesystem Quirks: Junctions & Path Limit Bypasses

### 1. Create Directory Junctions (Fast Symlinks without Admin Privileges)
When you need to share a massive folder (e.g., dataset, model weights, `node_modules`) between projects without copying gigabytes:
```cmd
mklink /J .\local_weights D:\SharedModels\Llama-3
```
* **Why `/J` (Junction)?** Standard directory symbolic links (`/D`) require Windows Administrator privileges. Directory Junctions (`/J`) **do not require Admin privileges** and work instantly.

### 2. Fix the 260-Character Max Path Limit (`subst`)
When a deeply nested project breaks with `PathTooLongException` or tooling fails to read files past the legacy 260-character Windows limit:
```cmd
subst X: C:\Users\admin\Documents\very\deep\nested\project\core
```
* **What it does**: Mounts the deep directory directly as virtual drive letter `X:\`.
* **Result**: `X:\engine.py` is now an ultra-short path. Tooling works without issues.
* **To unmount when done**:
  ```cmd
  subst X: /D
  ```

---

## 5. The Swiss Army Knife Built-in Utilities

### 1. Cryptographic Hash & Checksum Verification (`certutil`)
Never trust a downloaded compiler, AI model checkpoint, or binary without verifying its integrity:
```cmd
# Generate SHA256 checksum
certutil -hashfile model_weights.bin SHA256

# Generate MD5 checksum
certutil -hashfile package.zip MD5
```

### 2. Base64 Encode and Decode Files Natively
```cmd
# Encode binary or text file to Base64
certutil -encode payload.json payload.b64

# Decode Base64 string back to original file
certutil -decode payload.b64 payload.json
```

### 3. Pipe Output Directly to the Windows Clipboard (`clip`)
Never highlight and copy thousands of lines from the terminal window manually:
```cmd
# Pipe git log into clipboard
git log -n 5 --oneline | clip

# Copy system network configuration to clipboard
ipconfig /all | clip

# Copy an entire file's contents into clipboard
type config.json | clip
```
*Press `Ctrl + V` in your editor or browser to paste.*

### 4. Multi-Threaded High-Performance File Mirroring (`robocopy`)
Standard `copy` and File Explorer fail or hang on deep hierarchies and thousands of small files:
```cmd
robocopy src/ dest/ /MIR /MT:8 /XD .git node_modules __pycache__
```
* **Flags**:
  * `/MIR`: Mirrors a directory tree (deletes destination files that no longer exist in source).
  * `/MT:8`: Uses 8 parallel worker threads (up to 10x faster than standard copy).
  * `/XD`: Excludes specified directories.

---

## 6. Networking, DNS & API Diagnostics

### 1. Inspect HTTP Endpoints & Response Headers (`curl`)
Windows 10/11 includes native `curl`:
```cmd
# Inspect HTTP headers and status code only
curl -I https://api.github.com

# Verbose POST request with JSON payload
curl -v -X POST https://httpbin.org/post -H "Content-Type: application/json" -d "{\"status\":\"ok\"}"
```

### 2. Flush Corrupted / Stale DNS Cache
When you update DNS records or deploy to a new domain, but your machine keeps routing to the old IP:
```cmd
ipconfig /flushdns
```

### 3. Query Specific Nameservers Directly (`nslookup`)
Bypass local ISP caching to verify if global DNS servers (Google `8.8.8.8` or Cloudflare `1.1.1.1`) see your new DNS records:
```cmd
nslookup myapi.domain.com 1.1.1.1
nslookup -type=TXT myapi.domain.com 8.8.8.8
```

### 4. Native Port Forwarding Without Reverse Proxies (`netsh`)
Forward incoming traffic on port `8080` to an internal backend service running on port `3000` (run as Admin):
```cmd
# Add port proxy rule
netsh interface portproxy add v4tov4 listenport=8080 listenaddress=0.0.0.0 connectport=3000 connectaddress=127.0.0.1

# View all active port forwarding rules
netsh interface portproxy show all

# Delete port proxy rule
netsh interface portproxy delete v4tov4 listenport=8080 listenaddress=0.0.0.0
```

---

## 7. Windows Services & System Telemetry

### Inspect & Control Background Services (`sc`)
```cmd
# Query service status (e.g., PostgreSQL, Docker, MongoDB)
sc query "postgresql-x64-16"

# Stop a background service
sc stop "postgresql-x64-16"

# Start a background service
sc start "postgresql-x64-16"
```

### Fast Hardware & Memory Telemetry
```cmd
systeminfo | findstr /B /C:"OS Name" /C:"Total Physical Memory" /C:"Available Physical Memory"
```

### Inspect File Lock Owners (`openfiles`)
Check if files are locked by local network handles:
```cmd
openfiles /query
```

---

## 8. Shell Productivity: Aliases & Command Chaining

### Command Chaining Operators
* `A & B`: Run command A, then run command B regardless of outcome.
* `A && B`: Run command A; run command B **only if A succeeded** (exit code 0).
* `A || B`: Run command A; run command B **only if A failed** (exit code non-zero).
```cmd
npm run build && npm test || echo "BUILD OR TEST FAILED!"
```

### Persistent Aliases (`doskey`)
Create Linux-style command shortcuts in CMD:
```cmd
doskey ls=dir /B /O:N
doskey ll=dir /O:D /T:W
doskey gs=git status -sb
doskey gl=git log --oneline -n 10
```

---

## 9. Senior Developer Quick-Reference Matrix

| Problem / Task | The Senior Engineer Command | Why It's Better |
| :--- | :--- | :--- |
| **Port 8080 is blocked** | `netstat -ano \| findstr :8080` $\to$ `taskkill /PID <pid> /F /T` | Avoids rebooting machine to free zombie ports. |
| **Kill port 8080 in 1 step** | `for /f "tokens=5" %a in ('netstat -aon ^\| findstr :8080') do taskkill /f /pid %a` | Automated one-liner. |
| **Wrong Python version runs** | `where python` | Reveals exact PATH precedence order. |
| **Search code for a keyword** | `findstr /S /I /N "keyword" *.py` | Instant recursive search without external tools. |
| **Verify file SHA-256 hash** | `certutil -hashfile <file> SHA256` | Native cryptographic integrity verification. |
| **Copy CLI output to clipboard** | `<command> \| clip` | Zero manual selection errors. |
| **Bypass 260-char path limit** | `subst X: C:\very\deep\folder` | Creates instant short root drive. |
| **Symlink without Admin rights** | `mklink /J link target` | Directory junctions bypass admin requirements. |
| **High-speed directory copy** | `robocopy src dst /MIR /MT:8 /XD .git` | Multi-threaded, mirrors deletions, ignores `.git`. |
| **Clear stale DNS records** | `ipconfig /flushdns` | Eliminates stale DNS routing after deployments. |
| **Port forward without Nginx** | `netsh interface portproxy add v4tov4 ...` | Kernel-level TCP port forwarding built into Windows. |
