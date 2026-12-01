
# Git Workflow Practice

A hands-on project demonstrating Git and GitHub version control workflows.

## Objectives

- Track changes using Git.
- Work with branches.
- Resolve merge conflicts.
- Collaborate using Pull Requests.
- Manage remote repositories and releases.

## Branching Strategy

This project uses a simple feature-branch workflow.

- `main`: Contains the main project history and completed changes.
- `feature/*`: Used for developing individual features.
- `docs/*`: Used for documentation updates.

Changes are developed on separate branches, committed, and merged into `main` after review.

## Git Workflow

1. Create or switch to a feature branch.
2. Make changes to project files.
3. Stage changes using `git add`.
4. Commit changes using descriptive commit messages.
5. Push the branch to GitHub.
6. Open a Pull Request.
7. Review and merge the Pull Request into `main`.

## Merge Conflict Resolution

A merge conflict occurs when Git cannot automatically combine changes made to the same part of a file.

During this project, a conflict was created by modifying `app/index.html` differently on two branches.

The conflict was resolved by:

1. Opening the file containing conflict markers.
2. Reviewing both versions of the content.
3. Selecting the required changes.
4. Removing Git conflict markers.
5. Staging the resolved file using `git add`.
6. Completing the merge with `git commit`.

## Useful Git Commands

```bash
git status
git add .
git commit -m "descriptive commit message"
git switch -c feature/new-feature
git merge feature/new-feature
git pull origin main
git push -u origin feature/new-feature
git log --oneline --graph --all
```

## Collaboration

This project also demonstrates:

- Forking an existing GitHub repository.
- Cloning a fork locally.
- Creating a feature branch.
- Submitting a Pull Request to an upstream repository.
- Using GitHub for remote collaboration.
