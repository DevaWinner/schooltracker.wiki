This page describes how our team will use a simplified **Git Flow** model. We rely on:

- **`main`** for production-ready code.  
- **`develop`** for ongoing development and integration.  
- **Feature branches** to implement new features or fixes.  

Once `develop` is stable and tested, we merge it directly into `main` to deploy changes.

## Table of Contents

1. [Overview](#overview)  
2. [Primary Branches](#primary-branches)  
   - [Main Branch](#main-branch)  
   - [Develop Branch](#develop-branch)  
3. [Supporting Branches](#supporting-branches)  
   - [Feature Branches](#feature-branches)  
   - [Hotfix Branches](#hotfix-branches)  
4. [Workflow Steps](#workflow-steps)  
   - [Feature Workflow](#feature-workflow)  
   - [Hotfix Workflow](#hotfix-workflow)  
5. [Branch Naming Conventions](#branch-naming-conventions)  
6. [Pull Requests & Merging](#pull-requests--merging)  
7. [References](#references)  
8. [Final Notes](#final-notes)


---

## Overview

In this streamlined Git Flow approach:

- We eliminate the need for a **release** branch.  
- We use **`main`** for production and **`develop`** for integrating new features.  
- When `develop` is ready for release, it’s merged into **`main`**.  
- If a critical bug appears in production, a **hotfix** branch is created from **`main`**, then merged back into both **`main`** and **`develop`**.

---

## Primary Branches

### Main Branch

- **Branch Name:** `main`  
- **Purpose:** Holds production-ready code.  
- **Rules:**  
  1. **Deploy** from `main`.  
  2. Merge **only** from `develop` or `hotfix` branches.  

### Develop Branch

- **Branch Name:** `develop`  
- **Purpose:** Integrates completed features.  
- **Rules:**  
  1. **Feature** branches branch off from `develop`.  
  2. **Hotfix** merges also get applied here after merging into `main`.  
  3. When `develop` is stable and tested, merge it into `main` to deploy.

---

## Supporting Branches

### Feature Branches

- **Branch Name Convention:** `feature/<short-description>`  
- **Purpose:** Isolate work on a new feature, enhancement, or bug fix (non-critical).  
- **Lifecycle:**  
  1. Branch off from `develop`.  
  2. Implement the feature, commit, and push to remote.  
  3. Merge back into `develop` via a Pull Request once complete.

### Hotfix Branches

- **Branch Name Convention:** `hotfix/<issue-description>`  
- **Purpose:** For **urgent** fixes in production code.  
- **Lifecycle:**  
  1. Branch off from `main`.  
  2. Fix the production issue, test changes, then merge back into both `main` and `develop`.

---

## Workflow Steps

### Feature Workflow

1. **Create a Feature Branch**  
   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feature/<short-description>
   ```
2. **Work on the Feature**  
   - Commit frequently to keep track of progress.
   - Use meaningful commit messages, e.g., `feat: add user search functionality`.
3. **Open a Pull Request**  
   - PR from `feature/<short-description>` → `develop`.
   - After review and testing, merge into `develop`.
4. **Delete the Feature Branch**  
   - Once merged, delete the feature branch both locally and remotely.

### Hotfix Workflow

1. **Create a Hotfix Branch**  
   ```bash
   git checkout main
   git pull origin main
   git checkout -b hotfix/<issue-description>
   ```
2. **Fix the Critical Issue**  
   - Commit the fix and push to the remote branch.
   - Consider adding tests specifically for this issue if possible.
3. **Open a Pull Request**  
   - PR from `hotfix/<issue-description>` → `main`.
   - After approval, merge into `main`. If needed, tag a new patch version (e.g., `v1.0.1`).
4. **Merge to Develop**  
   - Important: Also merge `hotfix/<issue-description>` into `develop` so the fix exists in the upcoming version.

---

## Branch Naming Conventions

Use **kebab-case** to describe the branch purpose:

- **Features:** `feature/<short-description>`  
  - Example: `feature/user-profile`  
- **Hotfixes:** `hotfix/<issue-description>`  
  - Example: `hotfix/fix-login-bug`  

Keep names short and descriptive, avoiding spaces or uppercase letters.

---

## Pull Requests & Merging

1. **Pull Request Title**  
   - Summarize what the branch does, e.g., “Add user profile page.”
2. **Pull Request Description**  
   - Include details about changes, references to issues/tickets, or any relevant screenshots.
   - Link a pull request to an issue by using a supported keyword in the pull request's description so the issue is tracked as the pull request progresses see [This article](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)
3. **Code Review**  
   - Another team member reviews the changes, checks for conflicts, and ensures tests pass.
4. **Merge Strategy**  
   - Typically, **squash and merge** or **rebase and merge** to keep a clean history.
5. **Delete Merged Branches**  
   - After merging to `develop` or `main`, delete the branch to avoid clutter.

---

## References

- **Git Flow Original Concept:** [nvie.com/posts/a-successful-git-branching-model](https://nvie.com/posts/a-successful-git-branching-model/)
- **Git Branching Basics:** [Atlassian Git Tutorials](https://www.atlassian.com/git/tutorials/)

---

## Final Notes

- **No Release Branches:** We skip release branches and instead merge `develop` into `main` when ready.  
- **One‐click Deploys:** Our CI/CD pipeline will be configured to deploy from `main`, merges to `main` will trigger production deployments.  
- **Hotfix Priority:** Only use `hotfix` branches for **critical** production issues that cannot wait for the next merge from `develop`.  
- **Consistency:** Always follow naming conventions and ensure your local branches are up to date before starting new work.
