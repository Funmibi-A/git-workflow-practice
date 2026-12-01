
cat > README.md <<'EOF'
# Git Workflow Practice

A hands-on project demonstrating Git version control and GitHub collaboration workflows. The project covers repository initialization, staging, commits, branching, merging, conflict resolution, remote repositories, forks and Pull Requests.

## Project Objectives

The objectives of this project were to:

- Understand the fundamentals of Git and version control.
- Initialize and manage a local Git repository.
- Track changes using staging and commits.
- Work with branches to isolate development.
- Merge branches and resolve merge conflicts.
- Connect a local repository to GitHub.
- Push and pull changes between local and remote repositories.
- Fork an existing repository and contribute through a Pull Request.
- Document the workflow and maintain a record of the exercises.

## Technologies and Tools

- **Git:** Distributed version control system.
- **GitHub:** Remote repository hosting and collaboration platform.
- **Ubuntu 24.04 (WSL2):** Linux environment used for the exercises.
- **Visual Studio Code / Terminal:** Tools for editing files and executing Git commands.
- **HTML:** Used to create the sample application pages.
- **Markdown:** Used for project documentation.

## Repository Structure

```text
git-workflow-practice/
├── app/
│   ├── index.html
│   └── contact.html
├── docs/
│   └── notes.md
├── screenshots/
│   ├── 01-git-configuration.png
│   ├── 02-repository-initialization.png
│   └── ...
└── README.md
```

- `app/` contains the sample HTML application.
- `docs/` contains notes and learning documentation.
- `screenshots/` contains evidence of the practical exercises.
- `README.md` explains the project, workflow and outcomes.

## 1. Git Setup and Repository Initialization

### Git Configuration

Git requires a username and email address to identify the author of commits.

The following commands configure the identity used for commits:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Configuration can be checked with:

```bash
git config --list
```

### Repository Initialization

A new Git repository was initialized inside the project directory:

```bash
mkdir git-workflow-practice
cd git-workflow-practice
git init
```

The default working branch was set to `main`.

```bash
git branch -M main
```

### Creating Project Files

The initial project files were created:

```text
README.md
app/index.html
docs/notes.md
```

Git was then used to track changes to these files.

### Staging and Committing

Git uses three important areas:

1. **Working directory:** Where files are created or modified.
2. **Staging area:** Where changes are selected for the next commit.
3. **Repository:** Where committed snapshots are stored.

Commands demonstrated:

```bash
git status
git add README.md
git add app/index.html
git diff
git diff --staged
git commit -m "Initial commit: add project documentation and sample application"
```

Selective staging was also demonstrated by adding individual files instead of staging every change at once.

A second commit was created to add Git command notes.

### Git Setup and Fundamentals — Screenshots

![Git configuration](screenshots/01-git-configuration.png)

![Repository initialization](screenshots/02-repository-initialization.png)

![Project files created](screenshots/03-project-files-created.png)

![Selective staging](screenshots/04-selective-staging.png)

![First Git commit](screenshots/05-first-git-commit.png)

![Git diff](screenshots/06-git-diff.png)

![Second Git commit](screenshots/07-second-git-commit.png)

## 2. Branching and Feature Development

Branches allow developers to work on different features without directly modifying the main development branch.

The following branches were created during the exercise:

```text
main
feature/add-contact-page
feature/update-homepage
feature/conflict-demo
```

### Creating a Feature Branch

A new branch was created using:

```bash
git switch -c feature/add-contact-page
```

This created and switched to the new branch.

### Developing a Feature

A contact page was added to the sample application.

The changes were staged and committed:

```bash
git add app/contact.html
git commit -m "feat: add contact page"
```

The feature branch was then merged into `main`.

```bash
git switch main
git merge feature/add-contact-page
```

### Branch Isolation

Changes made on a feature branch remain separate from `main` until they are merged.

This makes it possible to develop and test features independently before integrating them into the main project.

### Branching and Merging — Screenshots

![Feature branch created](screenshots/08-feature-branch-created.png)

![Contact page staged](screenshots/09-contact-page-staged.png)

![Contact page committed](screenshots/10-contact-page-commit.png)

![Branch isolation](screenshots/11-branch-isolation.png)

![Feature branch merged](screenshots/12-feature-branch-merged.png)

## 3. Merge Conflict Resolution

A merge conflict occurs when Git cannot automatically combine changes made to the same part of a file.

For this exercise, different versions of `app/index.html` were created on separate branches.

When the branches were merged, Git identified conflicting changes and paused the merge.

### Resolving the Conflict

The conflict was resolved manually:

1. Opened the file containing the conflict.
2. Reviewed the competing versions.
3. Selected the required content from both versions.
4. Removed Git's conflict markers.
5. Saved the corrected file.
6. Staged the resolved file.
7. Completed the merge commit.

Commands used:

```bash
git status
git add app/index.html
git commit -m "merge: resolve homepage content conflict"
```

This exercise demonstrated why developers need to review conflicting changes instead of blindly accepting one version.

### Conflict Resolution — Screenshots

![Merge conflict](screenshots/13-git-merge-conflict.png)

![Conflict resolved](screenshots/14-merge-conflict-resolved.png)

![Merge commit](screenshots/15-merge-commit.png)

## 4. Connecting to GitHub and Remote Operations

After completing the initial local Git exercises, a public GitHub repository was created.

Repository: [Funmibi-A/git-workflow-practice](https://github.com/Funmibi-A/git-workflow-practice)

### Adding a Remote Repository

The GitHub repository was connected to the local project:

```bash
git remote add origin https://github.com/Funmibi-A/git-workflow-practice.git
```

The remote connection was checked using:

```bash
git remote -v
```

### Pushing Changes

The local `main` branch and feature branches were pushed to GitHub.

```bash
git push -u origin main
git push -u origin --all
```

### Pulling Remote Changes

A README update was made directly on GitHub to demonstrate how remote changes can be retrieved locally.

The local repository was updated using:

```bash
git pull origin main
```

Git successfully downloaded and integrated the remote changes.

### Remote Repository Operations — Screenshots

![GitHub repository created](screenshots/16-github-repository-created.png)

![Branches pushed](screenshots/17-all-branches-pushed.png)

![GitHub README update](screenshots/18-github-readme-update.png)

![Git pull successful](screenshots/19-git-pull-success.png)

## 5. Fork-and-Pull-Request Collaboration

Forking allows a developer to create their own copy of another user's repository and contribute changes without needing direct write access to the original project.

For this exercise, the public repository [octocat/Spoon-Knife](https://github.com/octocat/Spoon-Knife) was forked to my GitHub account.

My fork: [Funmibi-A/Spoon-Knife](https://github.com/Funmibi-A/Spoon-Knife)

### Contribution Workflow

The following steps were completed:

1. Forked the upstream repository on GitHub.
2. Cloned my fork to the local machine.
3. Created a documentation branch.
4. Updated the README with contributing workflow instructions.
5. Committed the changes.
6. Pushed the feature branch to my fork.
7. Opened a Pull Request against the original repository.

The contribution was submitted for review by the upstream repository maintainers.

[View submitted Pull Request #42517](https://github.com/octocat/Spoon-Knife/pull/42517)

This exercise demonstrated the fork-based contribution workflow commonly used in open-source projects.

### Fork and Pull Request — Screenshots

![Forked repository](screenshots/20-forked-repository.png)

![Fork feature branch](screenshots/21-fork-feature-branch.png)

![Contribution commit](screenshots/22-contribution-commit.png)

![Contribution branch pushed](screenshots/23-contribution-branch-pushed.png)

![Pull Request created](screenshots/24-pull-request-created.png)

## 6. Documentation Branch

A separate documentation branch was also created to practise organizing documentation changes independently of application development.

Branch:

```text
docs/branching-strategy
```

This demonstrated the use of documentation-specific branches alongside feature branches.

![Documentation branch created](screenshots/25-documentation-branch-created.png)

## 7. GitHub Pull Request and Merge

A Pull Request was created in my own repository to merge the project documentation into `main`.

Pull Request:

[PR #1 — Complete Git Workflow Project Documentation](https://github.com/Funmibi-A/git-workflow-practice/pull/1)

The Pull Request passed its available check and was successfully merged.

This demonstrated the complete workflow of:

- Creating a working branch.
- Committing changes.
- Pushing the branch to GitHub.
- Opening a Pull Request.
- Checking merge compatibility.
- Merging changes into `main`.

## 8. Useful Git Commands

| Command | Purpose |
|---|---|
| `git init` | Initialize a repository |
| `git clone <url>` | Clone a remote repository |
| `git status` | Check repository status |
| `git add <file>` | Stage a file |
| `git add .` | Stage all changes |
| `git diff` | View unstaged changes |
| `git diff --staged` | View staged changes |
| `git commit -m "message"` | Create a commit |
| `git log --oneline` | View commit history |
| `git branch` | List local branches |
| `git switch -c <branch>` | Create and switch to a branch |
| `git switch <branch>` | Switch branches |
| `git merge <branch>` | Merge a branch |
| `git remote -v` | View remote repositories |
| `git fetch` | Retrieve remote updates |
| `git pull` | Retrieve and integrate remote changes |
| `git push` | Upload local commits |
| `git branch -a` | List local and remote branches |

## 9. Branching Strategy

This project uses a simple feature-branch workflow.

- `main`: Contains the main project history and completed changes.
- `feature/*`: Used for developing individual features.
- `docs/*`: Used for documentation updates.

The general workflow is:

```text
Create branch
     |
Make changes
     |
Stage changes
     |
Commit changes
     |
Push branch to GitHub
     |
Open Pull Request
     |
Review and merge into main
```

This approach keeps development organized and makes it easier to review changes before merging them.

## 10. Key Lessons and Outcomes

Through this project, I gained practical experience with:

- Configuring Git and initializing repositories.
- Tracking changes through staging and commits.
- Understanding the difference between the working directory, staging area and repository.
- Creating branches and isolating feature development.
- Merging branches and resolving conflicts manually.
- Working with local and remote repositories.
- Synchronizing changes using `git push` and `git pull`.
- Contributing to an external repository using forks and Pull Requests.
- Using Pull Requests to review and merge changes into `main`.
- Maintaining project documentation and recording practical work.

## Conclusion

This project provided practical experience with Git and GitHub workflows used in software development and collaborative engineering environments.

The exercises covered the process from initializing a local repository to managing branches, resolving conflicts, working with remote repositories and submitting Pull Requests.

The project also provided an opportunity to practise documenting technical work and maintaining a clear version control history.

---

**Repository:** [Funmibi-A/git-workflow-practice](https://github.com/Funmibi-A/git-workflow-practice)

**Author:** [Funmibi-A](https://github.com/Funmibi-A)
EOF

