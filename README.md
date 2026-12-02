# GIT Assessment – HCL

A structured collection of 20 practical Git and GitHub workflow exercises covering repository initialization, staging and committing, `.gitignore` hygiene, remote syncing, SSH setup, branching, merging, conflict resolution, rebasing, and production release workflows.

---

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Repository Structure](#repository-structure)
- [Schedule & Commit Plan](#schedule--commit-plan)
- [Exercises, Details & Answers](#exercises-details--answers)
  - [Day 1 — November 26, 2026](#day-1--november-26-2026)
  - [Day 2 — November 27, 2026](#day-2--november-27-2026)
  - [Day 3 — November 28, 2026](#day-3--november-28-2026)
  - [Day 4 — November 29, 2026](#day-4--november-29-2026)
- [Usage](#usage)
- [Git Best Practices Covered](#git-best-practices-covered)
- [Author](#author)

---

## Overview

This repository contains 20 hands-on Git assignment solutions organized across four days (5 topics per day). Each file documents the step-by-step Git commands and explanations required to solve a real-world version control scenario, from starting a new project to resolving merge/rebase conflicts and shipping a feature branch to production.

---

## Prerequisites

- **Git** (v2.23+ recommended for `git switch` and `git init -b`)
- **GitHub Account** (for remote push, pull, cloning, and SSH key configuration)
- **OpenSSH** (for generating `ed25519` keys and testing `ssh -T git@github.com`)
- A terminal / command-line shell (PowerShell, Git Bash, or POSIX shell)

---

## Repository Structure

```text
.
├── .gitignore
├── README.md
├── Starting Version Control for a Billing Project
├── Configuring Identity and Making the First Commit
├── Committing Only the Finished Work
├── Joining a Team by Cloning the Repository
├── Publishing a Local Project to GitHub
├── Push Rejected Syncing with Teammates
├── Keeping Passwords and Build Files Out of Git
├── A Password Was Already Committed
├── Moving from HTTPS to SSH
├── Fixing the Last Commit Before Pushing
├── Create and Switch Branch
├── Rename and Delete Branches
├── Fast-Forward Merge
├── Merge with Merge Commit
├── Resolve Merge Conflict
├── Cancel a Merge
├── Rebase Feature Branch
├── Resolve Rebase Conflict
├── Merge or Rebase on Shared Branch
└── Release Week Feature Branch to Production
```

---

## Schedule & Commit Plan

| Day | Date | Topics Covered | Count |
| --- | --- | --- | --- |
| Day 1 | Nov 26, 2026 | Exercises 1–5 (Init, Config, Selective Commit, Clone, Push) | 5 |
| Day 2 | Nov 27, 2026 | Exercises 6–10 (Syncing, `.gitignore`, Untracking Secrets, SSH, Amend) | 5 |
| Day 3 | Nov 28, 2026 | Exercises 11–15 (Branching, Cleanup, FF Merge, Merge Commit, Merge Conflict) | 5 |
| Day 4 | Nov 29, 2026 | Exercises 16–20 (Abort Merge, Rebase, Rebase Conflict, Shared Branch Policy, Release Flow) | 5 |

---

## Exercises, Details & Answers

### Day 1 — November 26, 2026

#### 1. Starting Version Control for a Billing Project
- **File:** `Starting Version Control for a Billing Project`
- **Details:** Initialize a new Git repository with `main` as the default branch and inspect the initial working tree status.
- **Solution:**
  ```bash
  # Step 1: Initialise Git with main as the first branch
  git init -b main

  # Step 2: Check repository status
  git status
  ```

#### 2. Configuring Identity and Making the First Commit
- **File:** `Configuring Identity and Making the First Commit`
- **Details:** Configure global Git username and email identity, stage `index.html` and `style.css`, and create the initial commit.
- **Solution:**
  ```bash
  # Step 1: Set Git username globally
  git config --global user.name "Arjun Kumar"

  # Step 2: Set Git email globally
  git config --global user.email "arjun@example.com"

  # Step 3: Stage both files
  git add index.html style.css

  # Step 4: Create the first commit
  git commit -m "Add initial landing page"
  ```

#### 3. Committing Only the Finished Work
- **File:** `Committing Only the Finished Work`
- **Details:** Stage and commit only completed files (`attendance.py`, `report.py`) while leaving work-in-progress files unstaged, then verify repository status.
- **Solution:**
  ```bash
  # Step 1: Stage only the required files
  git add attendance.py report.py

  # Step 2: Commit the files
  git commit -m "Add attendance report"

  # Step 3: Check repository status
  git status
  ```

#### 4. Joining a Team by Cloning the Repository
- **File:** `Joining a Team by Cloning the Repository`
- **Details:** Clone an existing team repository into a custom `inventory` directory, navigate into it, and inspect commit history.
- **Solution:**
  ```bash
  # Step 1: Clone repository into inventory folder
  git clone https://github.com/techsoft/inventory-system.git inventory

  # Step 2: Move into the folder
  cd inventory

  # Step 3: Display commit history
  git log --oneline
  ```

#### 5. Publishing a Local Project to GitHub
- **File:** `Publishing a Local Project to GitHub`
- **Details:** Connect a local repository to a remote GitHub repository (`origin`), push `main` with upstream tracking, and verify configured remotes.
- **Solution:**
  ```bash
  # Step 1: Connect local repository to GitHub
  git remote add origin git@github.com:karthik/library-app.git

  # Step 2: Push main branch and set upstream
  git push -u origin main

  # Step 3: Verify configured remotes
  git remote -v
  ```

---

### Day 2 — November 27, 2026

#### 6. Push Rejected – Syncing with Teammates
- **File:** `Push Rejected Syncing with Teammates`
- **Details:** Resolve a rejected push by fetching remote changes, reviewing incoming commits on `origin/main`, merging them into local `main`, and pushing.
- **Solution:**
  ```bash
  # Step 1: Download latest remote changes
  git fetch origin

  # Step 2: Review commits from remote main
  git log main..origin/main --oneline

  # Step 3: Merge remote changes into local main
  git merge origin/main

  # Step 4: Push combined changes
  git push origin main
  ```

#### 7. Keeping Passwords and Build Files Out of Git
- **File:** `Keeping Passwords and Build Files Out of Git`
- **Details:** Create a `.gitignore` file to ignore `config.env`, `build/`, and `*.log` while allowing `audit.log` (`!audit.log`), then stage and commit source files.
- **Solution:**
  ```gitignore
  # Step 1: Create a .gitignore file

  # Ignore configuration file
  config.env

  # Ignore build folder
  build/

  # Ignore log files
  *.log

  # Allow audit log
  !audit.log
  ```
  ```bash
  # Step 2: Check repository status
  git status

  # Step 3: Stage required files
  git add main.c utils.c audit.log .gitignore

  # Step 4: Commit the files
  git commit -m "Add source files and gitignore"
  ```

#### 8. A Password Was Already Committed
- **File:** `A Password Was Already Committed`
- **Details:** Stop tracking a sensitive file (`config.env`) in Git without deleting the local copy on disk, commit the removal, and push to GitHub.
- **Solution:**
  ```bash
  # Step 1: Remove config.env from Git tracking
  # Keep the local file on the computer
  git rm --cached config.env

  # Step 2: Commit the change
  git commit -m "Stop tracking config.env"

  # Step 3: Push changes to GitHub
  git push origin main
  ```

#### 9. Moving from HTTPS to SSH
- **File:** `Moving from HTTPS to SSH`
- **Details:** Generate an `ed25519` SSH key pair, start `ssh-agent`, add the key, inspect the public key, test GitHub SSH connectivity, and update `origin` from HTTPS to SSH.
- **Solution:**
  ```bash
  # Step 1: Generate an SSH key
  ssh-keygen -t ed25519 -C "rahul@example.com"

  # Step 2: Start SSH agent
  eval "$(ssh-agent -s)"

  # Step 3: Add private key to SSH agent
  ssh-add ~/.ssh/id_ed25519

  # Step 4: Display public key
  cat ~/.ssh/id_ed25519.pub

  # Step 5: Test SSH connection to GitHub
  ssh -T git@github.com

  # Step 6: Change remote URL from HTTPS to SSH
  git remote set-url origin git@github.com:rahul/payroll.git

  # Step 7: Verify remote URL
  git remote -v
  ```

#### 10. Fixing the Last Commit Before Pushing
- **File:** `Fixing the Last Commit Before Pushing`
- **Details:** Add a forgotten file (`login.css`) to the previous unpushed commit and update the commit message using `--amend`.
- **Solution:**
  ```bash
  # Step 1: Stage the missing login.css file
  git add login.css

  # Step 2: Update the previous commit with the correct message
  git commit --amend -m "Add login page"

  # Step 3: Display commit history
  git log --oneline
  ```

---

### Day 3 — November 28, 2026

#### 11. Building a Feature Without Touching `main`
- **File:** `Create and Switch Branch`
- **Details:** Create and switch to a dedicated feature branch (`feature/search`) and verify the active branch and branch list.
- **Solution:**
  ```bash
  # Step 1: Create and switch to a new branch
  git switch -c feature/search

  # Step 2: Check current branch
  git branch --show-current

  # Step 3: List all branches
  git branch
  ```

#### 12. Renaming and Cleaning Up Branches
- **File:** `Rename and Delete Branches`
- **Details:** Fix a misspelled local branch (`featur/login` → `feature/login`), safely delete a merged local branch (`feature/signup`), and delete the corresponding remote branch.
- **Solution:**
  ```bash
  # Step 1: Rename branch
  git branch -m featur/login feature/login

  # Step 2: Delete local branch safely
  git branch -d feature/signup

  # Step 3: Delete remote branch
  git push origin --delete feature/signup
  ```

#### 13. Merging a Finished Feature in a Straight Line
- **File:** `Fast-Forward Merge`
- **Details:** Switch back to `main`, integrate `feature/search` using `--ff-only` to preserve a linear commit history, and inspect the commit graph.
- **Solution:**
  ```bash
  # Step 1: Switch to main
  git switch main

  # Step 2: Merge using fast-forward only
  git merge --ff-only feature/search

  # Step 3: View commit history
  git log --oneline --graph
  ```

#### 14. Merging Parallel Work with a Merge Commit
- **File:** `Merge with Merge Commit`
- **Details:** Merge `feature/reports` into `main` using `--no-ff` so an explicit merge commit records the feature branch history.
- **Solution:**
  ```bash
  # Step 1: Switch to main
  git switch main

  # Step 2: Merge with a merge commit
  git merge --no-ff -m "Merge feature/reports into main" feature/reports

  # Step 3: View commit history
  git log --oneline --graph
  ```

#### 15. Resolving a Merge Conflict in the Website Title
- **File:** `Resolve Merge Conflict`
- **Details:** Merge `feature/footer`, locate conflicted files, manually resolve the `<title>` conflict in `index.html` to `<title>TechSoft Student Portal</title>`, stage, and commit.
- **Solution:**
  ```bash
  # Step 1: Start merging
  git merge feature/footer

  # Step 2: Check conflicted files
  git status

  # Step 3: Edit index.html manually
  # Final content:
  # <title>TechSoft Student Portal</title>

  # Step 4: Stage resolved file
  git add index.html

  # Step 5: Complete merge
  git commit -m "Resolve title merge conflict"
  ```

---

### Day 4 — November 29, 2026

#### 16. Cancelling a Risky Merge
- **File:** `Cancel a Merge`
- **Details:** List conflicted files during a risky merge, abort the merge to restore the pre-merge state, and verify repository status.
- **Solution:**
  ```bash
  # Step 1: List conflicted files
  git diff --name-only --diff-filter=U

  # Step 2: Abort merge
  git merge --abort

  # Step 3: Check repository status
  git status
  ```

#### 17. Rebasing a Feature onto the Latest `main`
- **File:** `Rebase Feature Branch`
- **Details:** Replay `feature/profile` commits on top of the latest `main` using `git rebase`, inspect the linear graph, and fast-forward `main`.
- **Solution:**
  ```bash
  # Step 1: Switch to feature branch
  git switch feature/profile

  # Step 2: Rebase onto main
  git rebase main

  # Step 3: View commit history
  git log --oneline --graph

  # Step 4: Switch to main
  git switch main

  # Step 5: Fast-forward merge
  git merge --ff-only feature/profile
  ```

#### 18. Conflict in the Middle of a Rebase
- **File:** `Resolve Rebase Conflict`
- **Details:** Manually resolve a conflict in `pricing.c` (`#define DISCOUNT_RATE 15`), stage the file, and continue (or abort if needed) the rebase.
- **Solution:**
  ```bash
  # Step 1: Edit pricing.c manually
  # Final content:
  # #define DISCOUNT_RATE 15

  # Step 2: Stage resolved file
  git add pricing.c

  # Step 3: Continue rebase
  git rebase --continue

  # Step 4: Abort rebase (alternative)
  git rebase --abort
  ```

#### 19. Merge or Rebase on a Shared Branch?
- **File:** `Merge or Rebase on Shared Branch`
- **Details:** Safely integrate updates from `origin/main` into a shared remote branch (`feature/api`) by merging instead of rebasing to avoid rewriting shared history.
- **Solution:**
  ```bash
  # Step 1: Fetch latest changes
  git fetch origin

  # Step 2: Merge latest main into feature/api
  git merge origin/main

  # Step 3: Push updated feature branch
  git push origin feature/api
  ```

#### 20. Release Week: Feature Branch to Production
- **File:** `Release Week Feature Branch to Production`
- **Details:** End-to-end release workflow: create `feature/invoice`, commit changes, fetch and merge `origin/main`, resolve a conflict in `invoice.c`, push the feature branch, merge into `main` with `--no-ff`, push `main`, and clean up both local and remote feature branches.
- **Solution:**
  ```bash
  # Step 1: Create and switch to feature branch
  git switch -c feature/invoice

  # Step 2: Stage invoice file
  git add invoice.c

  # Step 3: Commit invoice changes
  git commit -m "Add invoice generation"

  # Step 4: Fetch latest remote changes
  git fetch origin

  # Step 5: Merge remote main into feature branch
  git merge origin/main

  # Step 6: Resolve conflict in invoice.c manually
  # Keep both changes and remove conflict markers

  # Step 7: Stage resolved file
  git add invoice.c

  # Step 8: Complete merge
  git commit -m "Resolve invoice merge conflict"

  # Step 9: Push feature branch
  git push -u origin feature/invoice

  # Step 10: Switch to main
  git switch main

  # Step 11: Merge feature branch with merge commit
  git merge --no-ff -m "Merge feature/invoice into main" feature/invoice

  # Step 12: Push main to GitHub
  git push origin main

  # Step 13: Delete local feature branch
  git branch -d feature/invoice

  # Step 14: Delete remote feature branch
  git push origin --delete feature/invoice
  ```

---

## Usage

1. Clone this repository:
   ```bash
   git clone https://github.com/Ponabinanth/GIT-Assessment--HCL.git
   cd GIT-Assessment--HCL
   ```
2. Open any exercise file directly to review the annotated step-by-step Git commands, or follow them sequentially from Day 1 through Day 4.

---

## Git Best Practices Covered

- Always use `main` as the primary branch (`git init -b main`) and verify state with `git status`.
- Never commit secrets (`config.env`, `.env`) or build artifacts (`build/`); enforce exclusions via `.gitignore` and use `git rm --cached` if already tracked.
- Prefer SSH authentication (`ed25519`) over HTTPS for secure, passwordless remote workflows.
- Never rewrite history (`git commit --amend`, `git rebase`) on shared/pushed branches; use `git merge` when syncing shared team branches.
- Clean up merged local and remote feature branches (`git branch -d` and `git push origin --delete`) after release.

---

## Author

- **GitHub:** [@Ponabinanth](https://github.com/Ponabinanth)
- **Repository:** [GIT-Assessment--HCL](https://github.com/Ponabinanth/GIT-Assessment--HCL)
