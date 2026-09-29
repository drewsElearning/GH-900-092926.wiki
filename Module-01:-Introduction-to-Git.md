# Module 01: Introduction to Git

> **Estimated Time:** 1.5 Hours  
> **Difficulty:** Beginner  
> **Certification Domain:** Understand Git and GitHub Basics  
> **Official Learning Path:** GitHub Foundations (GH-900)

---

# Module Overview

Welcome to your first step toward becoming proficient with GitHub and preparing for the GH-900 certification.

Before you can effectively use GitHub, collaborate with developers, automate workflows, or contribute to open-source projects, you must understand **Git**.

Git is the world's most widely used version control system. It allows individuals and teams to track changes, collaborate safely, maintain history, and restore previous versions of files when needed. Git serves as the underlying technology that powers GitHub. 【1-eb2fee】【2-8ed9b7】

---

# Learning Objectives

By the end of this module, you should be able to:

- Explain what version control is
- Understand why organizations use version control systems
- Describe distributed version control systems
- Explain the purpose of Git
- Configure Git for first-time use
- Create a Git repository
- Track changes using Git
- Create commits
- Understand Git history
- Understand basic branching concepts

---

# Module Roadmap

```text
1. What is Version Control?
2. Why Do We Need Version Control?
3. Centralized vs Distributed Version Control
4. What is Git?
5. Git Terminology
6. Installing Git
7. Configuring Git
8. Creating Your First Repository
9. Understanding the Git Workflow
10. Common Git Commands
11. Knowledge Check
12. Hands-On Lab
13. Module Summary
```

---

# 1. What is Version Control?

Version Control is a system that records changes made to files over time.

Instead of saving files like:

```text
Report.docx
Report_Final.docx
Report_Final_v2.docx
Report_Final_v3_REALLYFINAL.docx
```

Version control allows you to maintain a complete history of every change while keeping a single source of truth.

Each change is recorded as a version that can be reviewed, compared, or restored later. Git is the most popular version control system in use today. 【1-eb2fee】【2-8ed9b7】

---

## Why Version Control Matters

Without version control:

- Changes can be lost
- Users overwrite each other's work
- Mistakes are difficult to reverse
- Collaboration becomes difficult
- Auditing changes becomes nearly impossible

With version control:

- Every change is tracked
- History is preserved
- Teams can collaborate efficiently
- Changes can be reversed
- Development becomes more reliable

---

## Check Your Understanding

**Question 1**

What is the primary purpose of version control?

- A. Store files in the cloud
- B. Track and manage changes to files over time
- C. Increase computer performance
- D. Compress files

<details>
<summary>Answer</summary>

✅ B. Track and manage changes to files over time

</details>

---

# 2. Why Organizations Use Version Control

Modern organizations depend on version control because software and documents constantly evolve.

Examples include:

### Software Development

```text
Developer A fixes a bug
Developer B adds a feature
Developer C modifies documentation

All work occurs simultaneously.
```

### Infrastructure as Code

```text
Terraform
Bicep
ARM Templates
Ansible
```

### Documentation

```text
Wiki Pages
README Files
Knowledge Bases
Policies
```

Version control ensures that all changes are tracked and recoverable.

---

# Real-World Scenario

Imagine your team accidentally deletes a critical script used in production.

Without version control:

- Recovery may be impossible

With Git:

```bash
git revert
```

or

```bash
git checkout
```

can restore previous versions within seconds.

---

# 3. Centralized vs Distributed Version Control

## Centralized Version Control

A centralized system maintains one central server.

```text
      Server
        │
 ┌──────┼──────┐
 UserA UserB UserC
```

Examples:

- Team Foundation Version Control (TFVC)
- Subversion (SVN)

### Challenges

- Single point of failure
- Limited offline capabilities
- Reduced flexibility

---

## Distributed Version Control

Git uses a distributed model.

```text
Developer A  ←→ Repository
Developer B  ←→ Repository
Developer C  ←→ Repository
```

Each user contains a complete repository.

Benefits include:

- Full history on each machine
- Offline work capability
- Faster operations
- Better resilience

Git is a Distributed Version Control System (DVCS). 【1-eb2fee】

---

## Knowledge Check

Which statement describes Distributed Version Control?

- A. Only the server contains history
- B. Every user has a complete copy of the repository
- C. Users cannot work offline
- D. History is not maintained

<details>
<summary>Answer</summary>

✅ B. Every user has a complete copy of the repository

</details>

---

# 4. What is Git?

Git is an open-source distributed version control system created to track changes in files and support collaboration among multiple users. 【1-eb2fee】

Git enables users to:

- Create repositories
- Track modifications
- Save snapshots of work
- Create branches
- Merge changes
- Restore previous versions

---

## Git vs GitHub

Many beginners confuse Git and GitHub.

### Git

Git is a tool.

```text
Installed locally
Runs on your computer
Tracks changes
```

### GitHub

GitHub is a platform built around Git.

```text
Cloud-based platform
Repository hosting
Collaboration
Automation
Security
```

Think of Git as the engine and GitHub as the vehicle built around that engine. 【2-8ed9b7】【3-b19525】

---

# 5. Git Terminology

## Repository

A repository contains:

- Source code
- Documentation
- Configuration files
- Change history

Usually referred to as:

```text
repo
```

---

## Commit

A commit is a snapshot of your work at a specific point in time.

Example:

```text
Added login functionality
```

Every commit becomes part of the repository history.

---

## Branch

A branch represents an independent line of development.

Common branch:

```text
main
```

Example:

```text
main
 └── feature-login
```

---

## Merge

A merge combines changes from one branch into another.

```text
feature-login
       ↓
      main
```

---

# Interactive Exercise

Match the term to the definition:

| Term | Definition |
|--------|------------|
| Repository | ? |
| Commit | ? |
| Branch | ? |
| Merge | ? |

<details>
<summary>Show Answers</summary>

Repository = Project and history

Commit = Snapshot of changes

Branch = Isolated line of development

Merge = Combining branches

</details>

---

# 6. Installing Git

Download Git from:

https://git-scm.com

Verify installation:

```bash
git --version
```

Example output:

```bash
git version 2.x.x
```

---

# 7. Configuring Git

Git uses identity information when creating commits.

Configure your username:

```bash
git config --global user.name "John Doe"
```

Configure your email:

```bash
git config --global user.email "john@example.com"
```

Verify settings:

```bash
git config --list
```

---

# Knowledge Check

Why is Git configuration required?

- A. Install GitHub
- B. Track commit ownership
- C. Improve internet speed
- D. Create branches

<details>
<summary>Answer</summary>

✅ B. Track commit ownership

</details>

---

# 8. Create Your First Repository

Create a folder:

```bash
mkdir my-first-repo
```

Move into the folder:

```bash
cd my-first-repo
```

Initialize Git:

```bash
git init
```

Expected result:

```text
Initialized empty Git repository
```

---

# Repository Anatomy

```text
my-first-repo
│
├── .git
├── README.md
└── files
```

The hidden `.git` folder stores repository metadata and history.

---

# 9. Understanding the Git Workflow

Git follows a simple workflow.

```text
Working Directory
       ↓
     Staging
       ↓
      Commit
```

---

## Step 1: Create a File

```bash
echo "# My Project" > README.md
```

---

## Step 2: Check Status

```bash
git status
```

---

## Step 3: Stage Changes

```bash
git add README.md
```

---

## Step 4: Commit

```bash
git commit -m "Initial commit"
```

---

## Step 5: View History

```bash
git log
```

---

# Visual Workflow

```text
Create File
     ↓
git add
     ↓
git commit
     ↓
git log
```

---

# 10. Essential Git Commands

## View Status

```bash
git status
```

Shows:

- New files
- Modified files
- Staged files

---

## Stage All Changes

```bash
git add .
```

---

## Create Commit

```bash
git commit -m "Added documentation"
```

---

## View History

```bash
git log
```

---

## View Configuration

```bash
git config --list
```

---

## Display Help

```bash
git help
```

---

# Command Reference Cheat Sheet

| Command | Purpose |
|----------|----------|
| git init | Create repository |
| git status | View changes |
| git add | Stage changes |
| git commit | Save snapshot |
| git log | View history |
| git config | Configure Git |
| git help | Display help |

---

# Hands-On Lab

## Lab Goal

Create and use your first Git repository.

---

### Step 1

Create a repository.

```bash
mkdir gh900-lab
cd gh900-lab
git init
```

---

### Step 2

Create a README.

```bash
echo "# GH-900 Lab" > README.md
```

---

### Step 3

Check repository status.

```bash
git status
```

---

### Step 4

Stage files.

```bash
git add .
```

---

### Step 5

Commit changes.

```bash
git commit -m "First commit"
```

---

### Step 6

View repository history.

```bash
git log
```

---

# Scenario Challenge

You accidentally modified a file and want to verify what changed before committing.

Which command would you use first?

- A. git log
- B. git add
- C. git status
- D. git init

<details>
<summary>Answer</summary>

✅ C. git status

</details>

---

# Module Assessment

### Question 1

What is Git?

- A. Cloud Platform
- B. Distributed Version Control System
- C. Database
- D. Programming Language

✅ Answer: B

---

### Question 2

Which command creates a repository?

- A. git add
- B. git commit
- C. git init
- D. git status

✅ Answer: C

---

### Question 3

What does a commit represent?

- A. Backup server
- B. Branch
- C. Snapshot of changes
- D. User account

✅ Answer: C

---

### Question 4

Which command shows repository history?

- A. git log
- B. git add
- C. git init
- D. git branch

✅ Answer: A

---

# Module Summary

In this module, you learned:

- What version control is
- Why organizations use version control
- Differences between centralized and distributed systems
- Git fundamentals
- Common Git terminology
- Git installation and configuration
- Repository creation
- Git workflow fundamentals
- Essential Git commands

You are now ready to move to **Module 02: Introduction to GitHub**, where you will learn how GitHub builds on top of Git to enable collaboration, repository hosting, automation, and modern software development workflows. 【2-8ed9b7】【3-b19525】

---

# Additional Resources

### Microsoft Learn

- GitHub Foundations Learning Path
- Introduction to Git
- Introduction to GitHub

References: 【2-8ed9b7】【1-eb2fee】