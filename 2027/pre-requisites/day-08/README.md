# Day 08 – Git: Your First Repository

## Task
Today’s goal is to **track the changes in your files with Git**.

You will:
- Set up Git
- Create a repository
- Make 3 commits

---

## Expected Output
By the end of today, you should have:

1. A markdown file named: `day-08-git.md`
2. Screenshots: `git-log.png`

---

## Prerequisites
- Your `devops-day01` server, started (the public IP changes after a stop)
- Day 07 completed

---

## Guidelines

### Part 1: Set Up Git (10 minutes)
```bash
git --version                 # if missing: sudo apt install git -y
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

---

### Part 2: Create a Repository and First Commit (20 minutes)
```bash
mkdir ~/devops-practice && cd ~/devops-practice
git init -b main
echo "# DevOps Practice" > README.md
git status
git add README.md
git commit -m "Add README"
```

---

### Part 3: Two More Commits (20 minutes)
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

> When you are done, **stop** your instance in the EC2 console.

---

## Documentation Template

Create your `day-08-git.md` with this structure:

```markdown
# Day 08 – Git: Your First Repository

## Commands Used
[The commands and what each one did]

## Challenges Faced
[What went wrong and how you fixed it]

## What I Learned
- Difference between `git add` and `git commit`:
- What `git status` shows:
- Why a commit message should be clear:
```

---

## Why This Matters for DevOps
Code, pipelines and infrastructure files all live in Git. It is the starting point of every CI/CD pipeline.

---

## Submission
1. Open your fork of this repository on GitHub and go to `day-08/`
2. Click **Add file → Upload files**
3. Upload `day-08-git.md` and your screenshots
4. Click **Commit changes**

Hide IP addresses and account details in your screenshots.

---

## Learn in Public
Share your Day 08 progress on LinkedIn:

- Share your `git log --oneline` screenshot
- Mention one challenge you faced

Use hashtags:
```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
