# GitHub Tutorial Wiki

Welcome to the GitHub Tutorial! This guide will help you get started with the essential Git operations, including cloning the repository, adding changes, committing and pushing your changes, creating a new branch, and finally, opening a pull request.

## Table of Contents
1. [Cloning the Repository](#cloning-the-repository)
2. [Adding, Committing, and Pushing Changes](#adding-committing-and-pushing-changes)
3. [Creating a Branch](#creating-a-branch)
4. [Pushing a Branch](#pushing-a-branch)
5. [Creating a Pull Request](#creating-a-pull-request)

---

## Cloning the Repository
To start working on the project, you need to **clone** the repository to your local machine. Here are the steps:

1. Open your terminal or command prompt.
2. Run the following command to clone the repository:
   ```bash
   git clone git@github.com:BHLucca-tutorials/git_tutorial
   ```
   Replace `yourusername` and `your-repository` with the appropriate GitHub username and repository name.
3. Move into the newly created repository folder:
   ```bash
   cd your-repository
   ```

---

## Adding, Committing, and Pushing Changes
Once you have cloned the repository, you can make changes. To save those changes back to GitHub, follow these steps:

1. **Add Changes**: Stage your changes using the `git add` command:
   ```bash
   git add .
   ```
   This command stages all the changes in the current directory. You can also add specific files:
   ```bash
   git add filename.txt
   ```

2. **Commit Changes**: Commit your changes with a meaningful commit message:
   ```bash
   git commit -m "Your commit message here"
   ```

3. **Push Changes**: Push your changes to the remote repository on GitHub:
   ```bash
   git push origin main
   ```
   Replace `main` with the branch name you are working on if it is different.

---

## Creating a Branch
Creating a new branch allows you to work on features or fixes independently of the main codebase. Here's how to create a branch:

1. Use the following command to create a new branch:
   ```bash
   git checkout -b feature/branch-name
   ```
   Replace `branch-name` with a descriptive name for your feature or change.

2. To view all branches, use:
   ```bash
   git branch
   ```
   This command will list all local branches, and the active branch will be highlighted.

---

## Pushing a Branch
Once you have created a new branch and made your changes, you need to push the branch to GitHub:

1. Push the branch using the following command:
   ```bash
   git push origin feature/branch-name
   ```
   Replace `feature/branch-name` with the name of your branch.

---

## Creating a Pull Request
After pushing your branch to GitHub, you can create a **Pull Request (PR)** to merge your changes into the main branch.

1. Go to your repository on [GitHub](https://github.com).
2. Click on the **Pull Requests** tab.
3. Click **New Pull Request**.
4. Select the branch you want to merge into the `main` branch (or whichever branch is appropriate).
5. Add a title and description for your Pull Request.
6. Click **Create Pull Request**.

Your pull request is now created, and reviewers can comment or approve your changes.

---

### Need More Help?
If you need more detailed guidance or run into any issues, please feel free to reach out via the repository's **Issues** tab or consult the official [Git documentation](https://git-scm.com/doc).

