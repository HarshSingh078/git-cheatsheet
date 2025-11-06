# 🧠 Git Cheat Sheet — Harsh Singh

A quick reference guide for daily Git and GitHub workflow 🚀  
*(Perfect for React, Node, and full-stack projects)*

---

## 🔹 Initialize a new repository

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin <your-repo-URL>
git push -u origin main
```

---

## 🔹 Daily Workflow

```bash
git status           # Check what changed
git add .            # Stage all changes
git commit -m "Describe your update"
git push             # Push to GitHub
git pull             # Pull latest updates from GitHub
```

---

## 🔹 Undo / Fix Mistakes

| Situation | Command |
|------------|----------|
| Undo a staged file | `git restore --staged <file>` |
| Undo unstaged changes | `git restore <file>` |
| Undo last commit (keep changes) | `git reset --soft HEAD~1` |
| Undo last commit completely | `git reset --hard HEAD~1` |
| Discard untracked files | `git clean -fd` |

---

## 🔹 Branching & Merging

```bash
git branch feature/login        # Create a new branch
git checkout feature/login      # Switch to branch
git checkout -b feature/auth    # Create + switch to branch
git merge feature/login         # Merge branch into main
git branch -d feature/login     # Delete a branch
```

---

## 🔹 Sync & Remote Issues

| Problem | Solution |
|----------|-----------|
| No upstream branch | `git push --set-upstream origin main` |
| Non-fast-forward error | `git pull --rebase` then `git push` |
| Merge conflict | Fix manually → `git add .` → `git commit` |

---

## 🔹 Clean Up Repo

```bash
git fetch --prune
git branch -vv         # See all branches and tracking info
git branch -d oldbranch
```

---

## 🔹 Optional: Auto Setup Remote

Automatically link branches when pushing for the first time:

```bash
git config --global push.autoSetupRemote true
```

---

## 💡 Pro Tip

Keep your commits **small and descriptive**, e.g.:

```
git commit -m "Add login validation and form error messages"
```

---

Made with ❤️ by **Harsh Singh**  
Frontend Developer — *(HTML, CSS, Tailwind, JS, React, Next.js, Bootstrap)*  
[🌐 Portfolio](https://portfolio-indol-eta-64.vercel.app/) | [💻 GitHub](https://github.com/HarshSingh078)
