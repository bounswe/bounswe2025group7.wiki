# Introduction to Git

Git is a **distributed version control system** that allows developers to track changes in their code, collaborate with others, and manage projects efficiently. It was created by **Linus Torvalds** in 2005 and has become the industry standard for version control.

---

## Why Use Git?

Git offers several advantages, including:

- **Version Control:** Track changes and revert to previous versions if needed.
- **Collaboration:** Work on projects with multiple developers without conflicts.
- **Branching & Merging:** Create isolated branches for features, bug fixes, or experiments.
- **Distributed System:** Every developer has a full copy of the repository.
- **Efficiency:** Optimized for speed and performance.

---

## Basic Git Commands

Here are some fundamental Git commands to get started:

### 1. **Configuring Git**
Before using Git, set up your identity:
```sh
 git config --global user.name "Your Name"
 git config --global user.email "your.email@example.com"
```

### 2. **Initializing a Repository**
To start tracking a project with Git:
```sh
 git init
```
This creates a new Git repository in the current directory.

### 3. **Cloning a Repository**
To copy an existing repository from GitHub:
```sh
 git clone https://github.com/user/repository.git
```

### 4. **Checking Repository Status**
To check changes in your working directory:
```sh
 git status
```

### 5. **Adding Files to Staging Area**
To add specific files:
```sh
 git add filename
```
To add all changes:
```sh
 git add .
```

### 6. **Committing Changes**
Save changes with a message:
```sh
 git commit -m "Your commit message"
```

### 7. **Pushing Changes to Remote Repository**
To send your local commits to GitHub:
```sh
 git push origin main
```

### 8. **Pulling Latest Changes**
To fetch and merge changes from the remote repository:
```sh
 git pull origin main
```

### 9. **Creating a New Branch**
To create and switch to a new branch:
```sh
 git checkout -b new-branch
```

### 10. **Merging Branches**
To merge a branch into the main branch:
```sh
 git checkout main
 git merge new-branch
```

---

## Additional Git Resources

- [[Git Documentation](https://git-scm.com/doc)](https://git-scm.com/doc)
- [[GitHub Learning Lab](https://lab.github.com/)](https://lab.github.com/)
- [[Pro Git Book](https://git-scm.com/book/en/v2)](https://git-scm.com/book/en/v2)

