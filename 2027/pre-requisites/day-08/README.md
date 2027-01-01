# Day 08 – Git: Your First Repository

## Task
Today you start tracking your work with Git.

---

## What To Do
Start your `devops-day01` server first. Its public IP will have changed.

1. **Tell Git who you are.**

```bash
git --version                 # if missing: sudo apt install git -y
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

2. **Create a repository and make your first commit.**

```bash
mkdir ~/devops-practice && cd ~/devops-practice
git init -b main
echo "# DevOps Practice" > README.md
git status
git add README.md
git commit -m "Add README"
```

3. **Make two more commits**, then look at your history.

```bash
echo "- ls, cd, pwd" > commands.md
git add commands.md
git commit -m "Add basic commands"

echo "- chmod, chown" >> commands.md
git diff
git add commands.md
git commit -m "Add permission commands"

git log --oneline
```

When you finish, **stop** your server.

---

## Submission
In your fork, open `day-08/` and click **Add file → Upload files**. Upload `day-08-git.md` with 3 things you learned, plus these screenshots: `git-log.png`.

Hide IP addresses and account details in screenshots.

---

## Learn in Public
Post 2–3 lines on LinkedIn about your first commits, with a screenshot of `git log --oneline`.

```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
