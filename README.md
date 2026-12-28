# Version-Controlled DevOps Project with Git

## 1. Objective
To manage a DevOps project using Git and GitHub by following version control best practices, including repository initialization, branching, commits, pushing changes, and merging branches.

## 2. Tools Used
- Git
- GitHub
- Visual Studio Code
- Windows Command Prompt

## 3. Project Structure

```text
Elevate_lab_task04/
│
├── index.html
├── .gitignore
└── README.md
```

## 4. Tasks Performed

### Step 1: Initialize Git Repository
- Created a project folder.
- Initialized a Git repository using:

```bash
git init
```

- Renamed the default branch to main:

```bash
git branch -M main
```

### Step 2: Add and Commit Files
- Added project files to the staging area:

```bash
git add .
```

- Created the initial commit:

```bash
git commit -m "uploading"
```

### Step 3: Connect Local Repository to GitHub
- Created a GitHub repository named `Elevate_lab_task04`.
- Connected the local repository to GitHub:

```bash
git remote add origin https://github.com/namratha0212/Elevate_lab_task04
```

- Verified the remote connection:

```bash
git remote -v
```

- Pushed the main branch:

```bash
git push origin main
```

### Step 4: Create Development Branch
- Created and switched to the dev branch:

```bash
git checkout -b dev
```

- Pushed the branch to GitHub:

```bash
git push -u origin dev
```

### Step 5: Create Feature Branch
- Created and switched to the feature branch:

```bash
git checkout -b feature
```

- Pushed the feature branch:

```bash
git push -u origin feature
```

### Step 6: Make Changes in Feature Branch
- Updated `index.html`.
- Added and committed the changes:

```bash
git add .
git commit -m "Added feature description"
```

- Pushed the changes:

```bash
git push origin feature
```

### Step 7: Update Development Branch
- Switched to the dev branch:

```bash
git switch dev
```

- Updated `index.html` and committed the changes:

```bash
git commit -am "update index.html"
```

### Step 8: Synchronize Development Branch
- Pulled the latest remote changes:

```bash
git pull --rebase origin dev
```

- Resolved the conflict in `index.html`.
- Added the resolved file:

```bash
git add index.html
```

- Continued the rebase:

```bash
git rebase --continue
```

- Successfully pushed the updated dev branch:

```bash
git push origin dev
```

### Step 9: Merge Branches Using Pull Requests
- Opened the GitHub repository.
- Created a Pull Request from `feature` to `dev`.
- Reviewed and merged the changes.
- Created another Pull Request from `dev` to `main`.
- Reviewed and merged the development changes into main.

## 5. Git Commands Used

| Command | Purpose |
|---|---|
| `git init` | Initialize repository |
| `git add
