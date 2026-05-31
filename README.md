# 🚀 The Ultimate Git & GitHub Notes

Welcome! This is a straight-to-the-point Git and GitHub cheat sheet designed to bypass over-complicated tutorials and give you the exact definitions and commands you need.

---

## 💡 Core Concepts
* **Local:** Your physical computer or laptop.
* **Remote:** GitHub (the cloud website).
* **Git:** A local program that tracks file history, code changes, and feature updates. Great for collaboration.
* **GitHub:** A cloud platform that allows developers to store and manage their code using Git. It stores folders in the form of **Repositories (Repos)**.
* **README.md:** A text file at the root of your repository that provides details, instructions, or information about the project.
* **Clone:** Copying a repository from GitHub down onto your local machine. Using HTTPS is the easiest way via the command:
  ```bash
  git clone <https-link-from-github>
📦 The 4 Git File States
When you run git status, it displays the current state of your code files:

Untracked: Brand new files that Git is not watching yet (appears in red).

Modified: Existing files that you changed but have not saved to Git yet.

Staged: Files packed into the staging area and ready to be locked into a save point (appears in green).

Unmodified: Files that have not been changed since your last save point.

🛠️ Essential Terminal Commands
General Navigation
cd FolderName — Change directory (move inside a specific folder).

mkdir LocalRepo — Makes a brand new local folder named LocalRepo.

clear — Wipes the terminal screen clean.

Basic Git Commands
git status — Displays the exact state of your tracking files.

git add . — Stages all changes and untracked files, preparing them for a commit.

git push origin main — Explicitly sends your local code changes to the main branch on GitHub.

🔄 The Workflows (How to Actually Use It)
Saving Changes (VS Code ➡️ GitHub)
Run these 3 commands in order every single time you want to save your progress online:

Bash
git add .
git commit -m "your message here"
git push
🛑 Troubleshooting Common Errors
Error: fatal: not a git repository

Reason: You are in the wrong folder path.

Fix: Use cd FolderName to enter the exact directory where your project lives.

Error: fatal: The current branch main has no upstream branch

Reason: Your local branch isn't linked to GitHub's branch yet.

Fix: Run git push --set-upstream origin main once, or use GitHub Desktop to sync it visually with one click.

🌐 Bonus: Quick HTML Tags
<br> — Forces a break to move text to the next line.

<p>Your text here</p> — Prints a paragraph block with built-in spacing in HTML.