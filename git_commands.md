# The Complete Git Commands Encyclopedia (170 Exhaustive Commands & Interfaces)

> **Authoritative Exhaustive Reference**: Built directly from the Git core command registry. Covers all main porcelain tools, repository manipulation, history investigation, low-level object plumbing, foreign VCS bridges, sync daemons, and internal wire formats.

---

## Table of Contents

- **[Main Porcelain Commands (Core Daily Tools)](#main-porcelain-commands-core-daily-tools)** (46 commands)
- **[Ancillary Commands / Manipulators](#ancillary-commands--manipulators)** (12 commands)
- **[Ancillary Commands / Interrogators](#ancillary-commands--interrogators)** (17 commands)
- **[Interacting with Others (Foreign VCS & Email)](#interacting-with-others-foreign-vcs--email)** (11 commands)
- **[Low-level Commands / Manipulators (Plumbing)](#low-level-commands--manipulators-plumbing)** (20 commands)
- **[Low-level Commands / Interrogators (Plumbing)](#low-level-commands--interrogators-plumbing)** (22 commands)
- **[Low-level Commands / Syncing Repositories](#low-level-commands--syncing-repositories)** (5 commands)
- **[Low-level Commands / Internal Helpers](#low-level-commands--internal-helpers)** (18 commands)
- **[User-Facing Repository & Configuration Interfaces](#user-facing-repository--configuration-interfaces)** (8 commands)
- **[Developer Protocols, Wire Formats & Specifications](#developer-protocols,-wire-formats--specifications)** (11 commands)

---

## Main Porcelain Commands (Core Daily Tools)

### 1. `git add`

**What it does:**  
Adds file contents in the working directory to the Git staging area (the index). It tells Git which modified, deleted, or new files you want to include in the next commit snapshot.

**Key Flags & Options:**  
`-A` or `.` (stages all changes in working tree), `-p` / `--patch` (interactively review and stage individual code hunks), `-u` / `--update` (stages modifications and deletions of tracked files only, ignores untracked files), `-f` / `--force` (forces staging of files otherwise ignored by `.gitignore`).

**Practical Example (`e.g.`):**
```bash
# Stage a specific file
git add src/engine.py

# Stage all changes in the current directory and subdirectories
git add .

# Interactively choose which specific chunks of code to stage
git add -p
```

---

### 2. `git am`

**What it does:**  
Applies a series of patch files from an email mailbox (mbox format) onto the current branch. It reads email messages, extracts the author, commit message, and diff, and reconstructs the original commits with exact timestamps.

**Key Flags & Options:**  
`--continue` (resumes applying after resolving conflict), `--skip` (skips the current failing patch), `--abort` (halts the operation and restores the original branch tip), `--3way` (attempts a 3-way merge if the patch does not apply cleanly).

**Practical Example (`e.g.`):**
```bash
# Apply an entire series of patches received via email
git am 0001-fix-bug.patch 0002-add-tests.patch

# Apply patches from an mbox file with 3-way fallback
git am -3 < incoming_patches.mbox

# Resume after resolving a merge conflict
git am --continue
```

---

### 3. `git archive`

**What it does:**  
Packages a repository tree, tag, or commit into a zip or tar archive without the internal `.git` metadata directory. Ideal for creating exportable source distribution bundles.

**Key Flags & Options:**  
`--format=<tar|zip>` (archive format), `-o <file>` / `--output=<file>` (output filename), `--prefix=<prefix>/` (prepends a root directory inside the zip), `--remote=<url>` (archives from a remote repository).

**Practical Example (`e.g.`):**
```bash
# Export current HEAD as a clean zip file
git archive --format=zip --output=release_v1.0.zip HEAD

# Export a specific tag into a tarball with a top-level directory prefix
git archive --format=tar.gz --prefix=myapp-1.0/ -o myapp-1.0.tar.gz v1.0.0
```

---

### 4. `git backfill`

**What it does:**  
Downloads missing historical objects in a partial clone (such as a blobless `--filter=blob:none` or treeless clone). It repopulates the local object store so history can be traversed offline.

**Key Flags & Options:**  
`--min-batch-size=<n>` (minimum number of objects to request per batch), `--batch-size=<n>`.

**Practical Example (`e.g.`):**
```bash
# Backfill missing commit blobs into a partial clone repository
git backfill --min-batch-size=50
```

---

### 5. `git bisect`

**What it does:**  
Performs a binary search through the repository commit history to pinpoint the exact commit that introduced a bug or regression. It halves the search space at each step, turning a search of 1,000 commits into just 10 checks.

**Key Flags & Options:**  
`start` (initiates bisect wizard), `bad [<rev>]` (marks commit as broken), `good [<rev>]` (marks commit as working), `reset` (ends session and returns to original branch), `run <cmd>` (fully automates search via an exit-code test script).

**Practical Example (`e.g.`):**
```bash
# Start an interactive bisect session
git bisect start
git bisect bad HEAD
git bisect good v1.0.0
# Git checks out intermediate commits; after testing:
git bisect good   # or git bisect bad

# Automate the entire search with an automated test suite
git bisect run pytest tests/test_autograd.py
```

---

### 6. `git branch`

**What it does:**  
Lists, creates, renames, copies, or deletes branches in the repository. Branches in Git are simply lightweight movable pointers to commits.

**Key Flags & Options:**  
`-a` / `--all` (lists local and remote-tracking branches), `-d` (deletes branch safely only if merged), `-D` (forces deletion of unmerged branch), `-m` (renames a branch), `-v` / `-vv` (shows SHA and upstream tracking status), `--merged` / `--no-merged`.

**Practical Example (`e.g.`):**
```bash
# List all branches with last commit and upstream tracking
git branch -vv -a

# Create a new branch at current HEAD without switching to it
git branch feature/optimizer

# Rename the current active branch
git branch -m main

# Safely delete a merged branch
git branch -d feature/old-exp
```

---

### 7. `git bundle`

**What it does:**  
Packages objects and references into a single standalone binary file on disk. Allows moving Git history, commits, and branches across air-gapped or offline networks via USB drive without network access.

**Key Flags & Options:**  
`create <file> <git-rev-list-args>` (creates bundle file), `verify <file>` (checks if bundle is valid and complete), `list-heads <file>` (inspects branches in bundle), `unbundle <file>`.

**Practical Example (`e.g.`):**
```bash
# Pack all commits on main into a single file
git bundle create repo-backup.bundle main

# Clone directly from an offline bundle file on a different computer
git clone repo-backup.bundle my-offline-repo

# Pack only commits from the last 10 days
git bundle create patch.bundle --since=10.days.ago main
```

---

### 8. `git checkout`

**What it does:**  
Updates files in the working tree to match the version in the index or specified tree, or switches branches. (In modern Git, `git switch` is preferred for branches and `git restore` for files).

**Key Flags & Options:**  
`-b <new-branch>` (creates and checks out new branch), `-B <branch>` (resets/creates branch), `-f` / `--force` (discards local uncommitted changes), `--ours` / `--theirs` (checks out side during merge conflicts).

**Practical Example (`e.g.`):**
```bash
# Switch to an existing branch
git checkout develop

# Create and switch to a new feature branch
git checkout -b feature/model-parallel

# Discard changes to a single file and restore from HEAD
git checkout HEAD -- src/engine.py
```

---

### 9. `git cherry-pick`

**What it does:**  
Applies the exact changes introduced by one or more existing commits from any branch onto your current branch, creating new commits with identical diffs.

**Key Flags & Options:**  
`-n` / `--no-commit` (stages the patch changes without automatically committing), `-x` (appends a line stating '(cherry picked from commit ...)' to the message), `-e` / `--edit` (edit commit message before committing), `--abort` (cancels cherry-pick).

**Practical Example (`e.g.`):**
```bash
# Cherry-pick a specific commit hash onto current branch
git cherry-pick a1b2c3d4

# Cherry-pick without committing so you can inspect/modify changes
git cherry-pick -n e5f6a7b8

# Cherry-pick a range of commits
git cherry-pick b1..b5
```

---

### 10. `git citool`

**What it does:**  
Graphical alternative to `git commit`. Launches a standalone visual interface to view unstaged/staged diffs, craft commit messages, and commit changes.

**Key Flags & Options:**  
`--amend` (amends previous commit via the GUI).

**Practical Example (`e.g.`):**
```bash
# Open the visual commit tool
git citool

# Amend the previous commit using GUI
git citool --amend
```

---

### 11. `git clean`

**What it does:**  
Cleans the working tree by recursively removing files that are not under version control. Does not touch files tracked by Git.

**Key Flags & Options:**  
`-n` / `--dry-run` (shows what would be deleted without actually deleting), `-f` / `--force` (required safety flag to actually delete files), `-d` (removes untracked directories), `-x` (also deletes ignored files specified in `.gitignore`).

**Practical Example (`e.g.`):**
```bash
# Preview which untracked files will be removed
git clean -nd

# Permanently delete all untracked files and directories
git clean -fd

# Delete untracked files AND ignored build artifacts (.o, .pyc, build/)
git clean -fdx
```

---

### 12. `git clone`

**What it does:**  
Clones a remote repository into a new directory, creating remote-tracking branches for each branch in the cloned repository and creating an initial checked-out active branch.

**Key Flags & Options:**  
`--depth <n>` (creates a shallow clone with truncated history), `--branch <name>` (points HEAD to specific branch or tag), `--recurse-submodules` (initializes and clones nested submodules), `--bare` (clones without a working tree for server storage).

**Practical Example (`e.g.`):**
```bash
# Clone standard repository
git clone https://github.com/torvalds/linux.git

# Shallow clone (only latest commit snapshot, 10x faster download)
git clone --depth 1 https://github.com/pytorch/pytorch.git

# Clone repository and automatically initialize all submodules
git clone --recurse-submodules https://github.com/org/mono-project.git
```

---

### 13. `git commit`

**What it does:**  
Captures a permanent snapshot of the staged changes in the repository history. Each commit receives a unique cryptographic SHA hash, an author, a committer, timestamps, and a descriptive message.

**Key Flags & Options:**  
`-m <msg>` (commit message), `-a` / `--all` (automatically stage modified tracked files), `--amend` (amend the previous commit's message or staged files), `--no-verify` (bypasses pre-commit and commit-msg hooks), `-s` / `--signoff` (adds Signed-off-by trailer).

**Practical Example (`e.g.`):**
```bash
# Standard commit with descriptive message
git commit -m 'feat: implement topological sort in autograd engine'

# Stage all modified tracked files and commit in one step
git commit -am 'fix: handle zero-division edge case in loss'

# Add forgotten files or fix typos in the latest commit
git add forgotten_test.py
git commit --amend --no-edit
```

---

### 14. `git describe`

**What it does:**  
Finds the most recent reachable annotated or lightweight tag from a commit and produces a human-readable identifier (e.g. `v1.2.0-4-g2a1b3c`). Perfect for dynamic software build versioning.

**Key Flags & Options:**  
`--tags` (includes lightweight tags, not just annotated ones), `--always` (falls back to short commit SHA if no tags match), `--long` (always outputs full format including commit count), `--match <pattern>`.

**Practical Example (`e.g.`):**
```bash
# Get human readable version string for current commit
git describe --tags

# Use in build script to generate automatic version string
APP_VERSION=$(git describe --tags --always)
```

---

### 15. `git diff`

**What it does:**  
Shows changes between commits, commit and working tree, or between the working tree and the staging index. Visualizes insertions (`+`) and deletions (`-`).

**Key Flags & Options:**  
`--staged` / `--cached` (view differences between staged changes and HEAD), `HEAD` (view all uncommitted changes, staged + unstaged), `--stat` (view summary of files changed and line counts), `--name-only` (show modified filenames only), `--word-diff` (shows word-by-word diff inline).

**Practical Example (`e.g.`):**
```bash
# View unstaged changes in working directory
git diff

# View staged changes that will go into the next commit
git diff --staged

# Compare two branches
git diff main..feature-branch

# Compare a single file across two tags
git diff v1.0 v2.0 -- src/engine.py
```

---

### 16. `git fetch`

**What it does:**  
Downloads branches, tags, and commit objects from a remote repository into your local repository without merging them into your working branches. Updates remote-tracking references (`origin/main`).

**Key Flags & Options:**  
`--all` (fetches from all registered remotes), `--prune` / `-p` (deletes local remote-tracking branches that no longer exist on remote), `--tags` (fetches all tags), `--depth=<n>` (deepens or shortens shallow clone).

**Practical Example (`e.g.`):**
```bash
# Fetch latest changes from origin
git fetch origin

# Fetch all remotes and prune deleted branches
git fetch --all --prune

# Inspect what came in before merging
git log HEAD..origin/main --oneline
```

---

### 17. `git concept / interface: format-patch`

**What it does:**  
Prepares each commit in a given range as a separate email-ready patch file (`.patch` in mbox format), including diffs, commit metadata, and author details.

**Key Flags & Options:**  
`-o <dir>` / `--output-directory <dir>` (directory to store generated patches), `-n` / `--numbered` (numbers patches e.g. 0001, 0002), `--stdout` (prints patches to terminal), `-<n>` (prepares latest n commits).

**Practical Example (`e.g.`):**
```bash
# Generate patch files for the last 3 commits
git format-patch -3 HEAD -o patches/

# Generate patches for all commits on feature branch compared to main
git format-patch main..feature-branch
```

---

### 18. `git gc`

**What it does:**  
Runs Git garbage collection. Compresses file revisions into packfiles, removes unreachable dangling objects, updates auxiliary index files, and packs loose references.

**Key Flags & Options:**  
`--prune=<date>` (prunes loose objects older than date, defaults to 2 weeks ago), `--aggressive` (spends extra CPU time to achieve maximum compression ratio), `--auto` (only runs if needed).

**Practical Example (`e.g.`):**
```bash
# Run standard garbage collection and housecleaning
git gc

# Aggressive optimization on a repository before archiving
git gc --aggressive --prune=now
```

---

### 19. `git gitk`

**What it does:**  
The classic visual Tcl/Tk repository browser. Opens a graphical tree interface displaying branches, commit DAG history, authors, diffs, and tag references.

**Key Flags & Options:**  
`--all` (visualizes all branches and tags), `<path>` (filters history to a specific file).

**Practical Example (`e.g.`):**
```bash
# Open visual Git repository browser
gitk

# Open visual browser displaying all branches and refs
gitk --all
```

---

### 20. `git grep`

**What it does:**  
Fast text pattern search across tracked files, commits, trees, or index without requiring an external search utility. Highly optimized using Git's object cache.

**Key Flags & Options:**  
`-n` (shows line numbers), `-i` (case-insensitive), `-w` (match whole word), `-e <pattern>` (regex pattern), `--count` (shows match count per file), `-c`.

**Practical Example (`e.g.`):**
```bash
# Search for a function definition across all tracked files
git grep -n 'def topological_sort'

# Search across an older release tag
git grep 'class Value' v1.0.0

# Count occurrences of a keyword
git grep --count 'grad'
```

---

### 21. `git gui`

**What it does:**  
A portable Tcl/Tk graphical interface to Git. Allows staging files, staging partial lines/hunks, creating commits, managing branches, and pushing to remotes.

**Key Flags & Options:**  
`citool` (opens as commit tool), `browser <rev>` (browse tree).

**Practical Example (`e.g.`):**
```bash
# Launch the Git GUI client
git gui
```

---

### 22. `git init`

**What it does:**  
Creates an empty Git repository in the current directory or reinitializes an existing one. Creates the hidden `.git/` folder with object stores and configuration files.

**Key Flags & Options:**  
`--bare` (creates a central server repository without a working directory), `--initial-branch=<name>` (names the default branch e.g. `main`).

**Practical Example (`e.g.`):**
```bash
# Initialize a new Git repository
git init

# Initialize with 'main' as default branch
git init --initial-branch=main my-new-project

# Create a bare repository on a server
git init --bare /srv/git/shared.git
```

---

### 23. `git log`

**What it does:**  
Displays the commit logs and history of the repository. Extremely configurable with formatting flags, graph visualizations, and author/date filters.

**Key Flags & Options:**  
`--oneline` (one line per commit), `--graph` (ASCII visual branch graph), `--all` (all branches and tags), `-p` (shows patch diffs for each commit), `--stat` (shows line count stats), `-S <string>` (pickaxe: finds commits that added/removed string), `--author=<pattern>`.

**Practical Example (`e.g.`):**
```bash
# Beautiful visual git log graph
git log --oneline --graph --decorate --all

# View commits that touched a specific file
git log -p -2 src/engine.py

# Find commits that added or removed the word 'learning_rate'
git log -S 'learning_rate' --oneline
```

---

### 24. `git maintenance`

**What it does:**  
Configures and runs background maintenance tasks to optimize repository data (prefetching remotes, loose object packing, incremental repacking, commit-graph updates).

**Key Flags & Options:**  
`start` (enables system crontab/systemd timer for automatic background maintenance), `stop`, `run --task=<name>`, `register` (adds current repo to maintenance registry).

**Practical Example (`e.g.`):**
```bash
# Start automatic background maintenance for this repository
git maintenance start

# Manually run commit-graph optimization task
git maintenance run --task=commit-graph
```

---

### 25. `git merge`

**What it does:**  
Incorporates changes from the named branch or commit into the current branch. Performs either a fast-forward merge or a 3-way merge commit.

**Key Flags & Options:**  
`--no-ff` (always creates a merge commit even if fast-forward is possible), `--squash` (combines all commits from branch into a single staged change), `--abort` (aborts conflicted merge and restores pre-merge state), `-X <strategy-option>` (e.g. `-X ours` or `-X theirs`).

**Practical Example (`e.g.`):**
```bash
# Merge feature branch into current branch
git merge feature/optimizer

# Merge while forcing a merge commit for audit history
git merge --no-ff feature/autograd

# Abort a merge that encountered messy conflicts
git merge --abort
```

---

### 26. `git mv`

**What it does:**  
Moves or renames a file, directory, or symlink, automatically staging the rename in the Git index so history is preserved cleanly.

**Key Flags & Options:**  
`-f` / `--force` (forces renaming even if target file exists), `-k` (skips errors).

**Practical Example (`e.g.`):**
```bash
# Rename a file and stage the change
git mv old_name.py new_name.py

# Move a file to another folder
git mv test_ops.py tests/test_ops.py
```

---

### 27. `git notes`

**What it does:**  
Adds, inspects, or edits annotations attached to existing commits without changing the commit's cryptographic SHA hash.

**Key Flags & Options:**  
`add -m <msg>` (adds note to commit), `show` (displays note for commit), `list`, `remove`.

**Practical Example (`e.g.`):**
```bash
# Add review note to current commit
git notes add -m 'Approved by senior architect in code review #42' HEAD

# Show notes attached to commit
git notes show HEAD
```

---

### 28. `git pull`

**What it does:**  
Fetches changes from a remote branch and immediately merges (or rebases) them into the currently checked-out local branch. Combines `git fetch` + `git merge`.

**Key Flags & Options:**  
`--rebase` (rebases local commits on top of incoming remote commits to keep history linear), `--no-commit` (merges without committing), `--ff-only` (refuses to merge unless fast-forward is possible).

**Practical Example (`e.g.`):**
```bash
# Pull changes and merge into current branch
git pull origin main

# Pull changes using rebase instead of merge (clean history)
git pull --rebase origin main
```

---

### 29. `git push`

**What it does:**  
Uploads local branch commits, tags, and object files to a remote repository and updates remote branch pointers.

**Key Flags & Options:**  
`-u` / `--set-upstream` (links local branch to remote branch for future `git pull`/`git push`), `--force-with-lease` (safe force push that checks if remote was updated by someone else first), `--tags` (pushes all local tags), `--delete <branch>` (deletes remote branch).

**Practical Example (`e.g.`):**
```bash
# First push: push branch and set upstream tracking
git push -u origin main

# Safely force push rebased branch
git push --force-with-lease

# Delete a branch on the remote server
git push origin --delete old-feature-branch

# Push release tags to remote
git push origin --tags
```

---

### 30. `git range-diff`

**What it does:**  
Compares two commit ranges (for example, comparing an original feature branch with a rebased or amended version of that same branch) to show what changed between patch series iterations.

**Key Flags & Options:**  
`--stat` (shows line statistics), `--creation-factor=<percent>`.

**Practical Example (`e.g.`):**
```bash
# Compare feature branch before and after rebase
git range-diff main..feature-v1 main..feature-v2
```

---

### 31. `git rebase`

**What it does:**  
Reapplies commits from the current branch onto another base commit tip. Re-writes history to create a clean, linear commit progression without merge bubbles.

**Key Flags & Options:**  
`-i` / `--interactive` (opens editor to reorder, squash, edit, or drop commits), `--onto <newbase>`, `--abort` (aborts rebase and restores original branch state), `--continue` (continues rebase after resolving conflict), `--skip`.

**Practical Example (`e.g.`):**
```bash
# Rebase current branch on top of latest main branch
git rebase main

# Interactively squash and clean up the last 4 commits
git rebase -i HEAD~4

# Resume rebase after resolving a merge conflict
git add resolved_file.py
git rebase --continue
```

---

### 32. `git reset`

**What it does:**  
Resets the current HEAD to a specified commit state, optionally modifying the index (staging) and working tree depending on the mode.

**Key Flags & Options:**  
`--soft` (moves HEAD only; staged changes and working files remain intact), `--mixed` (default; moves HEAD and unstages changes, keeping working tree untouched), `--hard` (moves HEAD and wipes index AND working tree changes permanently).

**Practical Example (`e.g.`):**
```bash
# Undo the latest commit but keep changes staged for editing
git reset --soft HEAD~1

# Unstage all staged files without losing your code edits
git reset HEAD

# Dangerously discard ALL local commits, staging, and uncommitted code
git reset --hard origin/main
```

---

### 33. `git restore`

**What it does:**  
Restores working tree files and/or the staging index from a source (defaults to HEAD). Dedicated command replacing ambiguous legacy uses of `git checkout`.

**Key Flags & Options:**  
`--staged` (unstages files from the index without altering disk contents), `--worktree` (restores working tree file from staging), `--source=<tree-ish>` (restores file state from a specific commit or tag).

**Practical Example (`e.g.`):**
```bash
# Discard uncommitted edits in a file and revert to last commit
git restore src/engine.py

# Unstage a file that was accidentally staged with git add
git restore --staged config.json

# Restore a file to how it looked two commits ago
git restore --source=HEAD~2 src/models.py
```

---

### 34. `git revert`

**What it does:**  
Creates a new commit that inverts the exact diff introduced by an earlier commit. Safely rolls back bugs in production without rewriting published public history.

**Key Flags & Options:**  
`--no-commit` / `-n` (stages the inversion without making an immediate commit), `-m <parent-number>` (required when reverting a merge commit).

**Practical Example (`e.g.`):**
```bash
# Invert the latest commit and commit the rollback
git revert HEAD

# Invert a specific bad commit hash
git revert a1b2c3d4

# Revert a merge commit (keeping parent 1's mainline)
git revert -m 1 9f8e7d6c
```

---

### 35. `git rm`

**What it does:**  
Removes files from the working tree and stages the removal in the Git index so the deletion will be committed.

**Key Flags & Options:**  
`--cached` (untracks the file from Git index but leaves it physically on your disk), `-r` (recursively removes directories), `-f` / `--force` (overrides safety checks).

**Practical Example (`e.g.`):**
```bash
# Remove file from disk and stage its deletion
git rm old_script.py

# Untrack a file from Git (e.g. .env) while keeping it safely on disk
git rm --cached secrets.env

# Recursively remove an entire directory
git rm -r build_artifacts/
```

---

### 36. `git scalar`

**What it does:**  
A tool focused on large monorepos. Configures Git settings (sparse-checkout, fsmonitor, commit-graphs, scheduled maintenance) to maintain fast performance at massive scale.

**Key Flags & Options:**  
`clone <url>` (clones with optimal monorepo settings), `register`, `unregister`, `run <task>`.

**Practical Example (`e.g.`):**
```bash
# Clone a massive monorepo using optimal performance configurations
scalar clone https://github.com/microsoft/monorepo.git

# Register existing repository for scalar optimizations
scalar register
```

---

### 37. `git shortlog`

**What it does:**  
Summarizes `git log` output grouped by author name. Displays commit counts and commit subjects; ideal for preparing release changelogs.

**Key Flags & Options:**  
`-s` / `--summary` (suppresses commit subjects and shows total commit count per author), `-n` / `--numbered` (sorts authors by number of commits), `-e` / `--email` (includes email addresses).

**Practical Example (`e.g.`):**
```bash
# Generate author leaderboard sorted by commit count
git shortlog -s -n --all

# Show author contributions since last tag
git shortlog v1.0.0..HEAD
```

---

### 38. `git show`

**What it does:**  
Displays one or more Git objects (commits, blobs, trees, or annotated tags) in formatted human-readable output, including diffs and commit metadata.

**Key Flags & Options:**  
`--stat` (shows file statistics), `--name-only` (shows modified filenames), `--format=<format>`.

**Practical Example (`e.g.`):**
```bash
# Inspect the latest commit in full detail
git show HEAD

# Inspect a specific historical commit
git show a1b2c3d4

# View the content of a file from a specific branch without checking it out
git show main:src/engine.py
```

---

### 39. `git sparse-checkout`

**What it does:**  
Reduces working tree size in enormous repositories by checking out only a specified subset of directories matching cone patterns, ignoring the rest.

**Key Flags & Options:**  
`init --cone` (initializes cone mode), `set <paths>` (defines active directories), `add <paths>`, `list`, `disable` (restores full working tree).

**Practical Example (`e.g.`):**
```bash
# Enable sparse checkout in cone mode
git sparse-checkout init --cone

# Only populate the autograd module on disk, ignoring other directories
git sparse-checkout set src/autograd tests/

# View current sparse checkout patterns
git sparse-checkout list
```

---

### 40. `git stash`

**What it does:**  
Temporarily shelves (stashes) uncommitted dirty working directory changes and index state, returning your working tree to clean HEAD so you can switch tasks.

**Key Flags & Options:**  
`push -m <msg>` (saves stash with descriptive message), `pop` (reapplies latest stash and removes it from list), `apply` (reapplies stash without removing it), `list` (lists all stashes), `drop` (deletes a stash), `clear` (wipes all stashes), `-u` (includes untracked files).

**Practical Example (`e.g.`):**
```bash
# Stash current uncommitted work with a label
git stash push -u -m 'WIP: topological sort'

# List all saved stashes
git stash list

# Restore and apply the most recent stash
git stash pop

# Apply a specific older stash without deleting it
git stash apply stash@{1}
```

---

### 41. `git status`

**What it does:**  
Displays paths that have differences between the index file and the current HEAD commit, differences between the working tree and the index file, and untracked files.

**Key Flags & Options:**  
`-s` / `--short` (outputs in concise short format), `-b` / `--branch` (shows current branch and upstream ahead/behind count), `--ignored` (shows ignored files).

**Practical Example (`e.g.`):**
```bash
# Standard detailed repository status
git status

# Compact status showing branch and tracking status
git status -sb
```

---

### 42. `git submodule`

**What it does:**  
Initializes, updates, clones, or inspects nested Git repositories kept as subdirectories inside a parent Git repository.

**Key Flags & Options:**  
`add <url> <path>` (adds submodule), `init` (initializes config from `.gitmodules`), `update --recursive` (clones/updates nested submodules), `status`, `foreach <cmd>` (runs shell command in every submodule).

**Practical Example (`e.g.`):**
```bash
# Add an external repository as a submodule
git submodule add https://github.com/karpathy/micrograd.git vendor/micrograd

# Clone and update all submodules when setting up a fresh project
git submodule update --init --recursive

# Pull latest main branch in all submodules
git submodule foreach 'git pull origin main'
```

---

### 43. `git survey`

**What it does:**  
Gathers user feedback or configuration metrics regarding Git tool usage and experimental features.

**Key Flags & Options:**  
None

**Practical Example (`e.g.`):**
```bash
# Run git survey helper
git survey
```

---

### 44. `git switch`

**What it does:**  
Modern dedicated command to switch branches safely without the ambiguous file-reversion syntax of legacy `git checkout`.

**Key Flags & Options:**  
`-c <name>` / `--create <name>` (creates and switches to new branch), `-d` / `--detach` (detaches HEAD to an arbitrary commit), `-` (switches back to previous branch).

**Practical Example (`e.g.`):**
```bash
# Switch to main branch
git switch main

# Create and switch to a new branch in one command
git switch -c feature/tensor-algebra

# Switch back to the previous branch you were just working on
git switch -
```

---

### 45. `git tag`

**What it does:**  
Creates, lists, deletes, or verifies tags. Tags are immutable pointers to specific points in Git history, predominantly used to label release versions (e.g. `v1.0.0`).

**Key Flags & Options:**  
`-a` (creates an annotated tag containing author, date, and message), `-s` (cryptographically GPG-signs the tag), `-d` (deletes tag), `-l <pattern>` (lists matching tags), `-n` (shows tag annotations).

**Practical Example (`e.g.`):**
```bash
# Create a lightweight tag
git tag v0.1.0-alpha

# Create an annotated release tag with a message
git tag -a v1.0.0 -m 'Release version 1.0.0: stable scalar autograd engine'

# Delete a local tag
git tag -d v0.1.0-alpha

# Push all tags to remote server
git push origin --tags
```

---

### 46. `git worktree`

**What it does:**  
Manages multiple working trees attached to the same repository. Allows you to check out and simultaneously work on multiple different branches in separate directories without switching branches back and forth.

**Key Flags & Options:**  
`add <path> <branch>` (checks out branch in a new directory), `list` (lists all active worktrees), `remove <path>` (removes working tree), `prune` (cleans up stale worktree records).

**Practical Example (`e.g.`):**
```bash
# Check out a hotfix branch in a separate sibling directory
git worktree add ../hotfix-dir hotfix/critical-fix

# List all linked active working trees
git worktree list

# Remove working tree when work is completed
git worktree remove ../hotfix-dir
```

---

## Ancillary Commands / Manipulators

### 47. `git config`

**What it does:**  
Gets and sets repository, global, or system configuration options (user credentials, aliases, editor, merge tools).

**Key Flags & Options:**  
`--global`, `--system`, `--local`, `--list` / `-l`, `--get`, `--set`, `--unset`, `--edit` / `-e`.

**Practical Example (`e.g.`):**
```bash
git config --global user.name 'Sujit Huilgol'
git config --global user.email 'sujit@example.com'
git config --global core.editor 'code --wait'
git config --list --show-origin
```

---

### 48. `git fast-export`

**What it does:**  
Dumps Git repository history into a portable text stream format suitable for piped import into other version control systems or tools.

**Key Flags & Options:**  
`--all`, `--progress=<n>`, `--signed-tags=<verbatim|warn|warn-strip|strip|abort>`, `--tag-of-filtered-object=<abort|drop|rewrite>`.

**Practical Example (`e.g.`):**
```bash
git fast-export --all > repo-export.txt
git fast-export HEAD~5..HEAD | git fast-import
```

---

### 49. `git fast-import`

**What it does:**  
Backend for fast Git data importers. Rapidly converts a stream of commit and tree data into a native Git object database.

**Key Flags & Options:**  
`--stats`, `--quiet`, `--done`, `--date-format=<fmt>`.

**Practical Example (`e.g.`):**
```bash
git fast-import < repo-export.txt
```

---

### 50. `git filter-branch`

**What it does:**  
Legacy tool to rewrite Git revision history across branches (e.g. purging passwords, sensitive files, or altering author emails). (Note: `git-filter-repo` is modern successor).

**Key Flags & Options:**  
`--tree-filter <cmd>`, `--index-filter <cmd>`, `--env-filter <cmd>`, `--subdirectory-filter <dir>`, `-f` / `--force`.

**Practical Example (`e.g.`):**
```bash
git filter-branch --tree-filter 'rm -f secrets.env' HEAD
git filter-branch --subdirectory-filter src HEAD
```

---

### 51. `git mergetool`

**What it does:**  
Launches an external visual three-way merge resolution tool (VSCode, Meld, KDiff3, VimDiff) to resolve merge conflicts.

**Key Flags & Options:**  
`-t <tool>` / `--tool=<tool>`, `-y` / `--no-prompt`, `--tool-help`.

**Practical Example (`e.g.`):**
```bash
git mergetool
git mergetool -t vscode --no-prompt
```

---

### 52. `git pack-refs`

**What it does:**  
Packs loose individual reference files in `.git/refs/` into a single consolidated `.git/packed-refs` file for faster lookup and lower disk inode usage.

**Key Flags & Options:**  
`--all`, `--prune` (removes loose reference files once packed).

**Practical Example (`e.g.`):**
```bash
git pack-refs --all --prune
```

---

### 53. `git prune`

**What it does:**  
Prunes all unreachable/dangling objects from the object database that are no longer accessible from any ref or reflog.

**Key Flags & Options:**  
`-n` / `--dry-run` (shows what would be pruned without deleting), `-v` / `--verbose`, `--expire <time>`.

**Practical Example (`e.g.`):**
```bash
git prune --dry-run
git prune --expire=now
```

---

### 54. `git reflog`

**What it does:**  
Manages reference logs that record every movement of HEAD or branch tips. Critical for recovering commits lost during hard resets or accidental branch deletions.

**Key Flags & Options:**  
`show` (displays reflog history), `expire --expire=now --all` (purges old reflog entries), `delete`.

**Practical Example (`e.g.`):**
```bash
# View recent HEAD positions
git reflog

# Recover from an accidental destructive hard reset
git reset --hard HEAD@{1}
```

---

### 55. `git refs`

**What it does:**  
Migrates and inspects low-level reference storage database backends (e.g. traditional files backend vs modern binary reftable backend).

**Key Flags & Options:**  
`migrate --ref-format=<files|reftable>`, `verify`.

**Practical Example (`e.g.`):**
```bash
# Migrate repository to modern high-performance reftable format
git refs migrate --ref-format=reftable
```

---

### 56. `git remote`

**What it does:**  
Manages the set of tracked remote repositories (nicknames and URLs for upstream/origin servers).

**Key Flags & Options:**  
`-v` (verbose showing fetch/push URLs), `add <name> <url>`, `remove <name>`, `rename <old> <new>`, `set-url <name> <url>`, `prune <name>`.

**Practical Example (`e.g.`):**
```bash
git remote -v
git remote add origin https://github.com/rahul003/scalar-autograd.git
git remote set-url origin git@github.com:rahul003/scalar-autograd.git
git remote prune origin
```

---

### 57. `git repack`

**What it does:**  
Packs unpacked loose objects into packfiles and repackages existing packfiles into a consolidated, highly compressed packfile.

**Key Flags & Options:**  
`-a` (packs all objects), `-d` (deletes redundant packs after packing), `-f` (recomputes delta compression from scratch), `--depth=<n>`, `--window=<n>`.

**Practical Example (`e.g.`):**
```bash
git repack -a -d --depth=50 --window=50
```

---

### 58. `git replace`

**What it does:**  
Creates replace references to transparently substitute one object with another in history traversals without altering commit SHA hashes.

**Key Flags & Options:**  
`<object> <replacement>`, `-l` (lists replace refs), `-d <ref>` (deletes replacement), `--graft <commit> [<parent>...]`.

**Practical Example (`e.g.`):**
```bash
git replace 8a3f5b 4c2e1d
git replace -l
git replace -d 8a3f5b
```

---

## Ancillary Commands / Interrogators

### 59. `git annotate`

**What it does:**  
Older sibling of `git blame`. Annotates file lines with commit information and author details.

**Key Flags & Options:**  
`-r <revision>`, `-s` (suppress author name and timestamp), `-l` (show long rev).

**Practical Example (`e.g.`):**
```bash
git annotate src/engine.py
```

---

### 60. `git blame`

**What it does:**  
Annotates every line in a file with the commit ID, author name, and date when that line was last modified. Essential for debugging code regressions.

**Key Flags & Options:**  
`-L <start,end>` (limits inspection to specific line range), `-w` (ignores whitespace changes), `-C` (detects lines moved or copied from other files), `--show-email`.

**Practical Example (`e.g.`):**
```bash
git blame src/engine.py
git blame -L 40,75 -w src/engine.py
git blame -C -C src/engine.py
```

---

### 61. `git bugreport`

**What it does:**  
Collects detailed system, operating system, compiler, and Git build environment diagnostics into a single file to assist in filing official Git bug reports.

**Key Flags & Options:**  
`-o <path>` / `--output-directory <path>`, `--suffix <format>`, `--diagnose`.

**Practical Example (`e.g.`):**
```bash
git bugreport -o ./bug_reports
```

---

### 62. `git count-objects`

**What it does:**  
Counts loose objects and estimates disk space consumption of the repository database.

**Key Flags & Options:**  
`-v` / `--verbose` (detailed metrics on loose vs in-pack objects), `-H` / `--human-readable` (human-readable byte sizes e.g. MiB, GiB).

**Practical Example (`e.g.`):**
```bash
git count-objects -vH
```

---

### 63. `git diagnose`

**What it does:**  
Generates a comprehensive diagnostic zip archive containing repository statistics, config files, packfile counts, and system metrics.

**Key Flags & Options:**  
`-s <mode>` / `--mode=<all|stats>`, `-o <path>`.

**Practical Example (`e.g.`):**
```bash
git diagnose -o diagnostics.zip
```

---

### 64. `git difftool`

**What it does:**  
Opens an external visual diff application (VSCode, Meld, Beyond Compare) to compare files, commits, or staging areas.

**Key Flags & Options:**  
`-t <tool>` / `--tool=<tool>`, `-d` / `--dir-diff` (performs a whole-directory diff comparison), `-y` / `--no-prompt`.

**Practical Example (`e.g.`):**
```bash
git difftool -t vscode
git difftool -d main..feature
```

---

### 65. `git fsck`

**What it does:**  
Verifies the connectivity and integrity of the internal Git object database, identifying corrupted blobs, invalid trees, or dangling commits.

**Key Flags & Options:**  
`--full` (thorough verification), `--lost-found` (writes dangling objects to `.git/lost-found/`), `--unreachable`, `--strict`.

**Practical Example (`e.g.`):**
```bash
git fsck --full
git fsck --lost-found
```

---

### 66. `git gitweb`

**What it does:**  
The CGI script for the classic web frontend to Git repositories.

**Key Flags & Options:**  
Configured via `gitweb_config.perl`.

**Practical Example (`e.g.`):**
```bash
# Integrated into web server CGI scripts for GitWeb browser interface
```

---

### 67. `git help`

**What it does:**  
Displays official Git manual pages and concept guides in terminal or browser.

**Key Flags & Options:**  
`-a` / `--all` (lists all available commands), `-g` / `--guides` (lists concept guides), `--web` (opens documentation in web browser).

**Practical Example (`e.g.`):**
```bash
git help rebase
git help tutorial
git help everyday
```

---

### 68. `git instaweb`

**What it does:**  
Instantly starts a temporary local web server (using Webrick, Lighttpd, or Apache) and opens the repository in a web browser via GitWeb.

**Key Flags & Options:**  
`--httpd=<server>`, `--port=<port>`, `--stop` (stops daemon), `--restart`.

**Practical Example (`e.g.`):**
```bash
git instaweb --httpd=webrick --port=8080
git instaweb --stop
```

---

### 69. `git merge-tree`

**What it does:**  
Performs a merge of two tree objects without touching the index or working tree. Outputs merge results, conflict markers, or writes a new tree object.

**Key Flags & Options:**  
`--write-tree` (writes resulting tree object directly), `--messages`, `--name-only`, `--trivial`.

**Practical Example (`e.g.`):**
```bash
git merge-tree --write-tree main feature-branch
```

---

### 70. `git rerere`

**What it does:**  
Reuse Recorded Resolution: records how you resolved a merge conflict hunk and automatically reuses the exact same resolution if that conflict occurs again in rebasing.

**Key Flags & Options:**  
`status` (shows conflicted files recorded), `diff`, `clear`, `forget <path>`.

**Practical Example (`e.g.`):**
```bash
git config --global rerere.enabled true
git rerere status
git rerere diff
```

---

### 71. `git show-branch`

**What it does:**  
Visualizes multiple branches and their diverging commit histories in a column-aligned terminal layout.

**Key Flags & Options:**  
`-a` / `--all`, `-r` / `--remotes`, `--current`.

**Practical Example (`e.g.`):**
```bash
git show-branch --all
git show-branch main feature
```

---

### 72. `git verify-commit`

**What it does:**  
Validates the cryptographic GPG or SSH signature of one or more commit objects.

**Key Flags & Options:**  
`-v` / `--verbose` (prints detailed signature and key information), `--raw`.

**Practical Example (`e.g.`):**
```bash
git verify-commit HEAD
git verify-commit -v a1b2c3d4
```

---

### 73. `git verify-tag`

**What it does:**  
Validates the cryptographic GPG or SSH signature of one or more release tag objects.

**Key Flags & Options:**  
`-v` / `--verbose` (prints detailed signature and key information), `--raw`.

**Practical Example (`e.g.`):**
```bash
git verify-tag v1.0.0
git verify-tag -v v2.1.0
```

---

### 74. `git version`

**What it does:**  
Prints the installed version of Git executable on your operating system.

**Key Flags & Options:**  
`--build-options` (displays compiler and platform build configurations).

**Practical Example (`e.g.`):**
```bash
git version
git version --build-options
```

---

### 75. `git whatchanged`

**What it does:**  
Historical command displaying commit logs along with the diff-tree status of changed files for each commit.

**Key Flags & Options:**  
`-p` (shows diff patch), `--since=<date>`.

**Practical Example (`e.g.`):**
```bash
git whatchanged -p -2
```

---

## Interacting with Others (Foreign VCS & Email)

### 76. `git archimport`

**What it does:**  
Imports a GNU Arch repository into a Git repository.

**Key Flags & Options:**  
`-D <len>`, `-v`, `-T`.

**Practical Example (`e.g.`):**
```bash
git archimport archive/package
```

---

### 77. `git cvsexportcommit`

**What it does:**  
Exports a single Git commit to a CVS checkout.

**Key Flags & Options:**  
`-c`, `-p`, `-v`, `-w <cvs-dir>`.

**Practical Example (`e.g.`):**
```bash
git cvsexportcommit -w /path/to/cvs -c <commit-sha>
```

---

### 78. `git cvsimport`

**What it does:**  
Salvages an ancient CVS repository and imports all history and revisions into a native Git repository.

**Key Flags & Options:**  
`-d <CVSROOT>`, `-C <git-dir>`, `-r <remote>`, `-k`, `-u`.

**Practical Example (`e.g.`):**
```bash
git cvsimport -d :pserver:anon@cvs.org:/cvsroot -C myrepo module
```

---

### 79. `git cvsserver`

**What it does:**  
A CVS server emulator for Git, allowing legacy CVS clients to pull from and push to a Git repository.

**Key Flags & Options:**  
`export-minimal`, `base-path`.

**Practical Example (`e.g.`):**
```bash
git cvsserver server
```

---

### 80. `git imap-send`

**What it does:**  
Sends a collection of patches from stdin directly into an IMAP email drafts folder for manual sending.

**Key Flags & Options:**  
Configured via `imap.folder`, `imap.host`, `imap.user`, `imap.ssl`.

**Practical Example (`e.g.`):**
```bash
git format-patch -1 --stdout | git imap-send
```

---

### 81. `git p4`

**What it does:**  
Bidirectional bridge allowing Git users to import from, interact with, and submit changes to Perforce (P4) repositories.

**Key Flags & Options:**  
`clone //depot/path/to/project`, `sync`, `submit`.

**Practical Example (`e.g.`):**
```bash
git p4 clone //depot/proj@all myproj
git p4 submit
```

---

### 82. `git quiltimport`

**What it does:**  
Applies a quilt patchset onto the current repository branch.

**Key Flags & Options:**  
`--patches <dir>`, `--author <name>`.

**Practical Example (`e.g.`):**
```bash
git quiltimport --patches patches/
```

---

### 83. `git request-pull`

**What it does:**  
Summarizes pending changes into a standard pull request email body, listing commit summaries and diffstats for upstream maintainers.

**Key Flags & Options:**  
`-p` (shows patch diffs).

**Practical Example (`e.g.`):**
```bash
git request-pull v1.0.0 https://github.com/rahul003/scalar-autograd.git main
```

---

### 84. `git send-email`

**What it does:**  
Sends a series of patch files generated by `format-patch` directly via SMTP email to mailing lists or maintainers.

**Key Flags & Options:**  
`--to=<email>`, `--cc=<email>`, `--smtp-server=<host>`, `--dry-run`.

**Practical Example (`e.g.`):**
```bash
git send-email --to=maintainer@kernel.org patches/*.patch
```

---

### 85. `git svn`

**What it does:**  
Bidirectional operation between a Subversion (SVN) repository and Git, allowing you to use Git locally while interfacing with an enterprise SVN server.

**Key Flags & Options:**  
`clone <svn-url>`, `rebase` (fetches upstream svn commits), `dcommit` (commits local git history back into svn).

**Practical Example (`e.g.`):**
```bash
git svn clone http://svn.example.com/project/trunk -T trunk -b branches
git svn rebase
git svn dcommit
```

---

### 86. `git subtree`

**What it does:**  
Merges external sub-projects directly into a subdirectory of your main repository as actual commit snapshots (unlike submodules which only store a pointer SHA).

**Key Flags & Options:**  
`add --prefix=<dir> <url> <branch>`, `pull --prefix=<dir> <url> <branch>`, `push --prefix=<dir> <url> <branch>`, `--squash` (combines sub-project history into a single commit).

**Practical Example (`e.g.`):**
```bash
# Add an external library into vendor/micrograd as a merged subtree
git subtree add --prefix=vendor/micrograd https://github.com/karpathy/micrograd.git master --squash

# Pull latest upstream updates into the subtree
git subtree pull --prefix=vendor/micrograd https://github.com/karpathy/micrograd.git master --squash
```

---

## Low-level Commands / Manipulators (Plumbing)

### 87. `git apply`

**What it does:**  
Applies a diff or patch file directly to files in the working tree and/or index without creating a commit.

**Key Flags & Options:**  
`--check` (validates patch applicability without modifying disk), `--stat` (shows diffstat), `--cached` (applies directly to index).

**Practical Example (`e.g.`):**
```bash
git apply patch.diff
git apply --check patch.diff
```

---

### 88. `git checkout-index`

**What it does:**  
Copies files from the staging index to the working directory without updating HEAD.

**Key Flags & Options:**  
`-a` / `--all` (checks out all index files), `-f` / `--force`, `--prefix=<dir>/`.

**Practical Example (`e.g.`):**
```bash
git checkout-index -a -f --prefix=export/
```

---

### 89. `git commit-graph`

**What it does:**  
Writes and verifies Git commit-graph files to accelerate commit history traversals, generation number lookups, and log operations.

**Key Flags & Options:**  
`write --reachable`, `verify`, `--split`.

**Practical Example (`e.g.`):**
```bash
git commit-graph write --reachable
git commit-graph verify
```

---

### 90. `git commit-tree`

**What it does:**  
Low-level plumbing: creates a brand-new commit object given an explicit tree SHA hash and parent commit SHA hashes.

**Key Flags & Options:**  
`-p <parent-sha>` (parent commit), `-m <message>`, `-F <file>`.

**Practical Example (`e.g.`):**
```bash
git commit-tree 8a3f5b -m 'Initial commit created via plumbing'
git commit-tree 4c2e1d -p 8a3f5b -m 'Second commit'
```

---

### 91. `git hash-object`

**What it does:**  
Computes the unique object ID (SHA-1/SHA-256) hash for a file and optionally writes it into the Git object store as a blob.

**Key Flags & Options:**  
`-w` (writes object to database), `-t <blob|tree|commit|tag>`, `--stdin`.

**Practical Example (`e.g.`):**
```bash
git hash-object src/engine.py
git hash-object -w src/engine.py
```

---

### 92. `git index-pack`

**What it does:**  
Builds a pack index file (.idx) for an existing packed archive (.pack) so objects can be indexed and resolved quickly.

**Key Flags & Options:**  
`-v`, `-o <file>`, `--verify`.

**Practical Example (`e.g.`):**
```bash
git index-pack pack-12345.pack
```

---

### 93. `git merge-file`

**What it does:**  
Runs a three-way file merge on three files (current, base, other) directly without requiring a Git repository.

**Key Flags & Options:**  
`-p` (sends result to stdout), `-q` (quiet), `-L <label>`.

**Practical Example (`e.g.`):**
```bash
git merge-file -p my.py base.py their.py > merged.py
```

---

### 94. `git merge-index`

**What it does:**  
Runs a merge resolution program for conflicted files recorded in the index.

**Key Flags & Options:**  
`-a` (all files), `-o` (skip errors).

**Practical Example (`e.g.`):**
```bash
git merge-index git-merge-one-file -a
```

---

### 95. `git mktag`

**What it does:**  
Reads a tag definition from standard input and creates an annotated tag object in the object database.

**Key Flags & Options:**  
`--strict` (enforces strict validation).

**Practical Example (`e.g.`):**
```bash
git mktag < tag_definition.txt
```

---

### 96. `git mktree`

**What it does:**  
Reads standard `ls-tree` formatted text from stdin and writes a new tree object to Git object storage.

**Key Flags & Options:**  
`--missing`, `--batch`.

**Practical Example (`e.g.`):**
```bash
git ls-tree HEAD | git mktree
```

---

### 97. `git multi-pack-index`

**What it does:**  
Writes, verifies, or repacks multi-pack-index (MIDX) files to speed up object lookups across multiple packfiles.

**Key Flags & Options:**  
`write`, `verify`, `expire`, `repack`.

**Practical Example (`e.g.`):**
```bash
git multi-pack-index write
git multi-pack-index verify
```

---

### 98. `git pack-objects`

**What it does:**  
Creates a packed archive of objects (packfile and index) with delta compression from object lists on stdin.

**Key Flags & Options:**  
`--all`, `--revs`, `--stdout`.

**Practical Example (`e.g.`):**
```bash
git rev-list --objects HEAD | git pack-objects mypack
```

---

### 99. `git prune-packed`

**What it does:**  
Removes loose object files from disk that are already present in packfiles, freeing filesystem inodes.

**Key Flags & Options:**  
`-n` / `--dry-run`, `-q` / `--quiet`.

**Practical Example (`e.g.`):**
```bash
git prune-packed
```

---

### 100. `git read-tree`

**What it does:**  
Reads tree information given by a tree-ish into the staging index directory.

**Key Flags & Options:**  
`-m` (merge trees), `-u` (update work tree), `--reset`.

**Practical Example (`e.g.`):**
```bash
git read-tree -m -u HEAD
```

---

### 101. `git replay`

**What it does:**  
Replays commits on a new base without updating the working tree, designed for server-side or high-performance rebasing.

**Key Flags & Options:**  
`--onto <newbase>`, `--advance <branch>`.

**Practical Example (`e.g.`):**
```bash
git replay --onto main topic
```

---

### 102. `git symbolic-ref`

**What it does:**  
Reads, creates, and deletes symbolic references (such as `.git/HEAD` pointing to `refs/heads/main`).

**Key Flags & Options:**  
`-d` (deletes symbolic ref), `-q` (quiet), `--short`.

**Practical Example (`e.g.`):**
```bash
git symbolic-ref HEAD
git symbolic-ref HEAD refs/heads/main
```

---

### 103. `git unpack-objects`

**What it does:**  
Unpacks individual loose objects out of a packed archive (.pack file).

**Key Flags & Options:**  
`-n` (dry run), `-q` (quiet).

**Practical Example (`e.g.`):**
```bash
git unpack-objects < .git/objects/pack/pack-xxx.pack
```

---

### 104. `git update-index`

**What it does:**  
Directly registers file changes or staging states in the index file (supports skip-worktree and assume-unchanged flags).

**Key Flags & Options:**  
`--add`, `--remove`, `--assume-unchanged`, `--no-assume-unchanged`, `--skip-worktree`, `--refresh`.

**Practical Example (`e.g.`):**
```bash
# Ignore local changes to config file without touching .gitignore
git update-index --assume-unchanged local_config.json

# Resume tracking local changes
git update-index --no-assume-unchanged local_config.json
```

---

### 105. `git update-ref`

**What it does:**  
Safely updates or deletes the object name stored in a reference file, with transactional safety.

**Key Flags & Options:**  
`-m <reason>`, `-d` (deletes ref), `--create-reflog`.

**Practical Example (`e.g.`):**
```bash
git update-ref refs/heads/main a1b2c3d4
```

---

### 106. `git write-tree`

**What it does:**  
Creates a tree object from the current staging index and writes it to the object store, returning its SHA hash.

**Key Flags & Options:**  
`--missing-ok`, `--prefix=<prefix>/`.

**Practical Example (`e.g.`):**
```bash
git write-tree
```

---

## Low-level Commands / Interrogators (Plumbing)

### 107. `git cat-file`

**What it does:**  
Inspects raw objects in the Git database. Prints contents, object type (blob, tree, commit, tag), or byte size.

**Key Flags & Options:**  
`-p` (pretty print content), `-t` (show type), `-s` (show size in bytes), `-e` (check existence).

**Practical Example (`e.g.`):**
```bash
git cat-file -p HEAD
git cat-file -t HEAD
git cat-file -s 8a3f5b
```

---

### 108. `git cherry`

**What it does:**  
Finds commits on a topic branch that have not yet been applied to upstream (marks commits with `+` or `-`).

**Key Flags & Options:**  
`-v` (verbose showing commit subject).

**Practical Example (`e.g.`):**
```bash
git cherry -v main feature
```

---

### 109. `git diff-files`

**What it does:**  
Compares files in the working tree and the index file at a low plumbing level.

**Key Flags & Options:**  
`-p`, `-q`, `--raw`.

**Practical Example (`e.g.`):**
```bash
git diff-files -p
```

---

### 110. `git diff-index`

**What it does:**  
Compares a tree object to the index or working tree.

**Key Flags & Options:**  
`--cached` (compares tree to index), `-m`, `--name-only`.

**Practical Example (`e.g.`):**
```bash
git diff-index --cached HEAD
```

---

### 111. `git diff-pairs`

**What it does:**  
Low-level diff tool comparing paired object trees.

**Key Flags & Options:**  
`-p`, `--raw`.

**Practical Example (`e.g.`):**
```bash
git diff-pairs tree1 tree2
```

---

### 112. `git diff-tree`

**What it does:**  
Compares the content and mode of blobs found via two tree objects.

**Key Flags & Options:**  
`-r` (recursive), `-p`, `--root`, `--no-commit-id`.

**Practical Example (`e.g.`):**
```bash
git diff-tree -r HEAD~1 HEAD
```

---

### 113. `git for-each-ref`

**What it does:**  
Iterates over every reference and prints them using custom formatted string templates.

**Key Flags & Options:**  
`--format=<template>`, `--sort=<key>`, `--count=<n>`.

**Practical Example (`e.g.`):**
```bash
git for-each-ref --sort=-committerdate --format='%(committerdate:short) %(refname:short)' refs/heads/
```

---

### 114. `git for-each-repo`

**What it does:**  
Runs a Git command across a configured list of repositories.

**Key Flags & Options:**  
`--config=<key>`.

**Practical Example (`e.g.`):**
```bash
git for-each-repo --config=maintenance.repo status
```

---

### 115. `git get-tar-commit-id`

**What it does:**  
Extracts the commit ID from an archive tarball created by `git archive`.

**Key Flags & Options:**  
None

**Practical Example (`e.g.`):**
```bash
git get-tar-commit-id < release.tar
```

---

### 116. `git ls-files`

**What it does:**  
Displays information about files in the index and the working directory (staged, unstaged, ignored, unmerged).

**Key Flags & Options:**  
`-s` / `--stage` (shows file modes and SHA hashes), `-m` (modified), `-o` (others/untracked), `-u` (unmerged).

**Practical Example (`e.g.`):**
```bash
git ls-files -s
git ls-files -o --exclude-standard
```

---

### 117. `git ls-remote`

**What it does:**  
Queries a remote repository over the network and lists references (branches, tags, HEADs) without cloning.

**Key Flags & Options:**  
`--heads`, `--tags`, `-t`, `-h`.

**Practical Example (`e.g.`):**
```bash
git ls-remote --heads https://github.com/torvalds/linux.git
```

---

### 118. `git ls-tree`

**What it does:**  
Lists the contents of a tree object, like `ls -la` for Git internal tree snapshots.

**Key Flags & Options:**  
`-r` (recursive), `-t` (shows tree objects as well as blobs), `-d` (trees only), `--name-only`.

**Practical Example (`e.g.`):**
```bash
git ls-tree HEAD
git ls-tree -r --name-only HEAD
```

---

### 119. `git merge-base`

**What it does:**  
Finds the best common ancestor(s) between two commits for three-way merges.

**Key Flags & Options:**  
`--is-ancestor`, `--all`, `--octopus`.

**Practical Example (`e.g.`):**
```bash
git merge-base main feature
git merge-base --is-ancestor HEAD main
```

---

### 120. `git name-rev`

**What it does:**  
Finds symbolic names (branch/tag relative names) for given commit SHA hashes.

**Key Flags & Options:**  
`--tags`, `--refs=<pattern>`, `--name-only`.

**Practical Example (`e.g.`):**
```bash
git name-rev 33db5f4d
git rev-parse HEAD | git name-rev --stdin
```

---

### 121. `git pack-redundant`

**What it does:**  
Identifies redundant pack files whose objects are already present in other packfiles.

**Key Flags & Options:**  
`--all`, `--alt-odb`.

**Practical Example (`e.g.`):**
```bash
git pack-redundant --all
```

---

### 122. `git rev-list`

**What it does:**  
Lists commit objects in reverse chronological order, the internal engine behind `git log`.

**Key Flags & Options:**  
`--count`, `--max-parents=<n>`, `--all`, `--objects`.

**Practical Example (`e.g.`):**
```bash
git rev-list HEAD --count
git rev-list --max-parents=0 HEAD
```

---

### 123. `git rev-parse`

**What it does:**  
Resolves parameters and converts human references (branches, tags, HEAD~2) into full SHA commit hashes.

**Key Flags & Options:**  
`--show-toplevel`, `--is-inside-work-tree`, `--short`, `--verify`.

**Practical Example (`e.g.`):**
```bash
git rev-parse HEAD
git rev-parse --show-toplevel
```

---

### 124. `git show-index`

**What it does:**  
Reads a packed archive index file (.idx) and dumps contents to stdout.

**Key Flags & Options:**  
None

**Practical Example (`e.g.`):**
```bash
git show-index < .git/objects/pack/pack-123.idx
```

---

### 125. `git show-ref`

**What it does:**  
Lists references along with their associated object IDs in a local repository.

**Key Flags & Options:**  
`--heads`, `--tags`, `--verify`, `-s` / `--hash`.

**Practical Example (`e.g.`):**
```bash
git show-ref --heads
```

---

### 126. `git unpack-file`

**What it does:**  
Creates a temporary file with a blob object's content and prints the temp file name.

**Key Flags & Options:**  
None

**Practical Example (`e.g.`):**
```bash
git unpack-file e69de29bb2d1d6434b8b29ae775ad8c2e48c5391
```

---

### 127. `git var`

**What it does:**  
Prints a Git logical variable (such as `GIT_AUTHOR_IDENT` or `GIT_EDITOR`).

**Key Flags & Options:**  
`-l` (lists all variables).

**Practical Example (`e.g.`):**
```bash
git var GIT_AUTHOR_IDENT
git var GIT_EDITOR
```

---

### 128. `git verify-pack`

**What it does:**  
Validates packed Git archive files (.pack) and prints statistics on delta compression and object sizes.

**Key Flags & Options:**  
`-v` (verbose), `-s` (stat-only).

**Practical Example (`e.g.`):**
```bash
git verify-pack -v .git/objects/pack/*.pack
```

---

## Low-level Commands / Syncing Repositories

### 129. `git daemon`

**What it does:**  
A really simple TCP Git server daemon listening on port 9418 for anonymous `git://` network access.

**Key Flags & Options:**  
`--export-all`, `--base-path=<path>`, `--listen=<ip>`, `--port=<port>`.

**Practical Example (`e.g.`):**
```bash
git daemon --reuseaddr --base-path=/srv/git/ --export-all --verbose
```

---

### 130. `git fetch-pack`

**What it does:**  
Plumbing command: client-side program that receives packfiles from `upload-pack`.

**Key Flags & Options:**  
`--all`, `--depth=<n>`.

**Practical Example (`e.g.`):**
```bash
git fetch-pack git://server/repo.git refs/heads/main
```

---

### 131. `git http-backend`

**What it does:**  
Server-side CGI program to serve Git repository contents over HTTP/HTTPS with Smart HTTP protocol.

**Key Flags & Options:**  
Configured via Apache/Nginx FastCGI wrapper.

**Practical Example (`e.g.`):**
```bash
SetEnv GIT_PROJECT_ROOT /srv/git
SetEnv GIT_HTTP_EXPORT_ALL
```

---

### 132. `git send-pack`

**What it does:**  
Plumbing command: pushes objects and updates refs to another repository over a native connection.

**Key Flags & Options:**  
`--all`, `--force`, `--verbose`.

**Practical Example (`e.g.`):**
```bash
git send-pack git://server.internal/repo.git main
```

---

### 133. `git update-server-info`

**What it does:**  
Updates auxiliary info files (`info/refs`, `objects/info/packs`) in the repository to help dumb HTTP servers.

**Key Flags & Options:**  
`-f` / `--force`.

**Practical Example (`e.g.`):**
```bash
git update-server-info -f
```

---

## Low-level Commands / Internal Helpers

### 134. `git check-attr`

**What it does:**  
Displays Git attributes (e.g., eol, diff, merge filters defined in `.gitattributes`) for given file paths.

**Key Flags & Options:**  
`-a` / `--all`, `--stdin`.

**Practical Example (`e.g.`):**
```bash
git check-attr -a src/engine.py
```

---

### 135. `git check-ignore`

**What it does:**  
Debugs `.gitignore` rules by showing which pattern caused a specific file path to be ignored.

**Key Flags & Options:**  
`-v` (verbose showing exact gitignore file and line number), `-n` (non-matching).

**Practical Example (`e.g.`):**
```bash
git check-ignore -v build/temp.o
```

---

### 136. `git check-mailmap`

**What it does:**  
Verifies canonical author name and email address mappings defined in `.mailmap`.

**Key Flags & Options:**  
`--stdin`.

**Practical Example (`e.g.`):**
```bash
git check-mailmap 'Author <author@example.com>'
```

---

### 137. `git check-ref-format`

**What it does:**  
Ensures that a reference name string complies with Git's ref naming rules.

**Key Flags & Options:**  
`--branch`, `--normalize`.

**Practical Example (`e.g.`):**
```bash
git check-ref-format 'refs/heads/feature/test'
```

---

### 138. `git column`

**What it does:**  
Formats text data into neatly aligned terminal columns.

**Key Flags & Options:**  
`--mode=<mode>`, `--width=<width>`.

**Practical Example (`e.g.`):**
```bash
git branch | git column --mode=column
```

---

### 139. `git credential`

**What it does:**  
Retrieves and stores user authentication credentials through configured helper programs.

**Key Flags & Options:**  
`fill`, `approve`, `reject`.

**Practical Example (`e.g.`):**
```bash
echo 'protocol=https\nhost=github.com' | git credential fill
```

---

### 140. `git credential-cache`

**What it does:**  
Helper daemon to cache credentials in memory for a specified timeout period.

**Key Flags & Options:**  
`--timeout=<seconds>`, `exit`.

**Practical Example (`e.g.`):**
```bash
git config --global credential.helper 'cache --timeout=3600'
```

---

### 141. `git credential-store`

**What it does:**  
Helper storage backend to store credentials on disk in unencrypted plain text.

**Key Flags & Options:**  
`--file=<path>`.

**Practical Example (`e.g.`):**
```bash
git config --global credential.helper store
```

---

### 142. `git fmt-merge-msg`

**What it does:**  
Formats a standard automated merge commit message based on the branches being merged.

**Key Flags & Options:**  
`-m <msg>`, `--log`.

**Practical Example (`e.g.`):**
```bash
git fmt-merge-msg < .git/FETCH_HEAD
```

---

### 143. `git hook`

**What it does:**  
Manages and runs Git hooks (e.g., pre-commit, commit-msg, post-merge) from the CLI.

**Key Flags & Options:**  
`run <hook-name>`, `list`.

**Practical Example (`e.g.`):**
```bash
git hook run pre-commit
```

---

### 144. `git interpret-trailers`

**What it does:**  
Adds or updates structured metadata key-value trailers (e.g., `Signed-off-by:`, `Co-authored-by:`) in commit messages.

**Key Flags & Options:**  
`--trailer <token=value>`, `--in-place`.

**Practical Example (`e.g.`):**
```bash
git interpret-trailers --trailer 'Signed-off-by: Sujit <sujit@example.com>' commit_msg.txt
```

---

### 145. `git mailinfo`

**What it does:**  
Extracts patch and metadata (author, date, subject) from a single email message.

**Key Flags & Options:**  
`-k` (keep subject), `-u` (utf-8).

**Practical Example (`e.g.`):**
```bash
git mailinfo msg patch < email.eml
```

---

### 146. `git mailsplit`

**What it does:**  
Splits a UNIX mbox file or Maildir into individual numbered email patch files.

**Key Flags & Options:**  
`-o <dir>`, `-d <prec>`.

**Practical Example (`e.g.`):**
```bash
git mailsplit -o. mbox
```

---

### 147. `git merge-one-file`

**What it does:**  
Standard helper script called by `merge-index` to resolve conflicts on a single file.

**Key Flags & Options:**  
None

**Practical Example (`e.g.`):**
```bash
git merge-one-file base current other path mode
```

---

### 148. `git patch-id`

**What it does:**  
Computes a unique stable hash ID for a patch, ignoring line numbers and whitespace differences.

**Key Flags & Options:**  
`--stable`, `--unstable`.

**Practical Example (`e.g.`):**
```bash
git diff HEAD~1 | git patch-id
```

---

### 149. `git sh-i18n`

**What it does:**  
Git's internal shell script internationalization setup code.

**Key Flags & Options:**  
None

**Practical Example (`e.g.`):**
```bash
# Sourced by Git shell scripts: . gettext.sh
```

---

### 150. `git sh-setup`

**What it does:**  
Common Git shell script setup code providing standard helper routines.

**Key Flags & Options:**  
None

**Practical Example (`e.g.`):**
```bash
# Sourced by Git internal shell scripts: . git-sh-setup
```

---

### 151. `git stripspace`

**What it does:**  
Cleans up trailing whitespace, empty lines, and comments from commit messages or input files.

**Key Flags & Options:**  
`-s` (strip whitespace), `-c` (strip comment lines).

**Practical Example (`e.g.`):**
```bash
cat commit_msg.txt | git stripspace
```

---

## User-Facing Repository & Configuration Interfaces

### 152. `git concept / interface: attributes`

**What it does:**  
Git Attributes (`.gitattributes`): Defines per-path settings such as line ending conversions (CRLF/LF), custom diff drivers, merge strategies, and export-subst keywords.

**Key Flags & Options:**  
Path patterns and attribute assignments: `* text=auto`, `*.py diff=python`, `*.jpg binary`.

**Practical Example (`e.g.`):**
```bash
# In .gitattributes:
* text=auto eol=lf
*.png binary
secrets.env filter=git-crypt
```

---

### 153. `git concept / interface: cli`

**What it does:**  
Git Command-Line Interface conventions: Standard flags across commands (e.g. `-C <path>`, `-c <key>=<val>`, `--exec-path`, `--bare`, `--no-pager`).

**Key Flags & Options:**  
`-C <path>` (runs command as if started in `<path>`), `-c <name>=<value>` (sets one-time config).

**Practical Example (`e.g.`):**
```bash
git -C /path/to/repo status
git -c user.name='Temporary' commit -m 'Temporary author commit'
```

---

### 154. `git concept / interface: hooks`

**What it does:**  
Git Hooks: Client-side and server-side executable scripts triggered by events like committing (`pre-commit`, `commit-msg`), pushing (`pre-push`), and receiving (`pre-receive`, `post-receive`).

**Key Flags & Options:**  
Located in `.git/hooks/` executable files.

**Practical Example (`e.g.`):**
```bash
# Make pre-commit hook executable
chmod +x .git/hooks/pre-commit
```

---

### 155. `git concept / interface: ignore`

**What it does:**  
Git Ignore Rules (`.gitignore`): Specifies deliberately untracked files that Git should ignore (build directories, binaries, virtual environments, secrets).

**Key Flags & Options:**  
Globbing patterns: `/dir/`, `*.pyc`, `!important.txt`, `**/temp/`.

**Practical Example (`e.g.`):**
```bash
# In .gitignore:
__pycache__/
*.pyc
.env
venv/
```

---

### 156. `git concept / interface: mailmap`

**What it does:**  
Git Mailmap (`.mailmap`): Maps multiple historical author names and email aliases to a single canonical name and email in logs and shortlogs.

**Key Flags & Options:**  
Format: `Proper Name <proper@email.xx> <commit@email.xx>`.

**Practical Example (`e.g.`):**
```bash
# In .mailmap:
Sujit Huilgol <sujit@example.com> sujit.h@oldmail.com
```

---

### 157. `git concept / interface: modules`

**What it does:**  
Git Modules (`.gitmodules`): Records the path, URL, and tracking branch for each submodule embedded in the repository.

**Key Flags & Options:**  
Configured via `[submodule "path"]` blocks.

**Practical Example (`e.g.`):**
```bash
# In .gitmodules:
[submodule "vendor/micrograd"]
	path = vendor/micrograd
	url = https://github.com/karpathy/micrograd.git
```

---

### 158. `git concept / interface: repository-layout`

**What it does:**  
Git Repository Layout: The exact internal anatomy of the `.git` directory (`HEAD`, `index`, `objects/`, `refs/`, `logs/`, `config`, `hooks/`, `info/`).

**Key Flags & Options:**  
Internal filesystem structure.

**Practical Example (`e.g.`):**
```bash
# Inspect Git internal directory layout
ls -la .git/
```

---

### 159. `git concept / interface: revisions`

**What it does:**  
Git Revision Specifiers: The syntax used to reference commits, ranges, and ancestry (e.g. `HEAD~1`, `HEAD^`, `main..feature`, `main...feature`, `branch@{yesterday}`).

**Key Flags & Options:**  
`~<n>` (nth generation ancestor), `^<n>` (nth parent of merge), `..` (commits reachable from B but not A), `...` (symmetric difference).

**Practical Example (`e.g.`):**
```bash
git log HEAD~3..HEAD
git diff main...feature
```

---

## Developer Protocols, Wire Formats & Specifications

### 160. `git concept / interface: format-bundle`

**What it does:**  
Git Bundle Binary Format: The file structure specifications for Git bundle archive files containing packfiles and reference prerequisites.

**Key Flags & Options:**  
Bundle header and packfile payload specifications.

**Practical Example (`e.g.`):**
```bash
git bundle verify repo.bundle
```

---

### 161. `git concept / interface: format-chunk`

**What it does:**  
Chunk-based File Formats: The internal format used by commit-graph and multi-pack-index files to store chunk tables for fast random access.

**Key Flags & Options:**  
Chunk IDs and table offsets.

**Practical Example (`e.g.`):**
```bash
git commit-graph verify
```

---

### 162. `git concept / interface: format-commit-graph`

**What it does:**  
Git Commit Graph Format: The binary representation of the commit directed acyclic graph (DAG) enabling $O(1)$ topological traversals.

**Key Flags & Options:**  
Binary commit-graph layout specifications.

**Practical Example (`e.g.`):**
```bash
git commit-graph write --reachable
```

---

### 163. `git concept / interface: format-index`

**What it does:**  
Git Index File Format (`.git/index`): The binary binary format of the staging area cache containing file modes, SHA-1/SHA-256 hashes, timestamps, and stat caches.

**Key Flags & Options:**  
Index format versions 2, 3, and 4.

**Practical Example (`e.g.`):**
```bash
git ls-files --stage
```

---

### 164. `git concept / interface: format-pack`

**What it does:**  
Git Packfile Format: The compressed container format (`.pack`) and index (`.idx`) using zlib delta compression and variable-length integer encodings.

**Key Flags & Options:**  
Pack index v1 and v2 formats.

**Practical Example (`e.g.`):**
```bash
git verify-pack -v .git/objects/pack/*.pack
```

---

### 165. `git concept / interface: format-signature`

**What it does:**  
Git Cryptographic Signature Formats: Specifications for OpenPGP and SSH signatures embedded directly into commit and tag headers.

**Key Flags & Options:**  
GPG / SSH signature headers in commits.

**Practical Example (`e.g.`):**
```bash
git log --show-signature
```

---

### 166. `git concept / interface: protocol-capabilities`

**What it does:**  
Git Protocol Capabilities: The handshaking capabilities negotiated between Git client and server (multi_ack, thin-pack, side-band, agent).

**Key Flags & Options:**  
Negotiation during git-fetch-pack and git-upload-pack.

**Practical Example (`e.g.`):**
```bash
GIT_TRACE_PACKET=1 git fetch
```

---

### 167. `git concept / interface: protocol-common`

**What it does:**  
Things common to various Git network protocols (pkt-line formatting, flush packets, delimiter packets).

**Key Flags & Options:**  
Pkt-line formatted strings.

**Practical Example (`e.g.`):**
```bash
GIT_TRACE_PACKET=1 git ls-remote
```

---

### 168. `git concept / interface: protocol-http`

**What it does:**  
Git HTTP / Smart HTTP Transfer Protocol: How clients and servers communicate via HTTP GET/POST endpoints (`info/refs?service=git-upload-pack`).

**Key Flags & Options:**  
Smart HTTP wire protocol specifications.

**Practical Example (`e.g.`):**
```bash
GIT_CURL_VERBOSE=1 git clone https://github.com/org/repo.git
```

---

### 169. `git concept / interface: protocol-pack`

**What it does:**  
Git Pack Transfer Protocol: The mechanics of how packfiles are negotiated and streamed between upload-pack and fetch-pack.

**Key Flags & Options:**  
HAVES and WANTS negotiation exchange.

**Practical Example (`e.g.`):**
```bash
GIT_TRACE_PACKET=1 git pull
```

---

### 170. `git concept / interface: protocol-v2`

**What it does:**  
Git Wire Protocol Version 2: Modern Git communication protocol enabling filtered fetching, stateless operations, and server-side capability advertisements.

**Key Flags & Options:**  
Enabled via `git -c protocol.version=2`.

**Practical Example (`e.g.`):**
```bash
git -c protocol.version=2 clone https://github.com/torvalds/linux.git
```

---
