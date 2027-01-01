# Day 10 – Git: Push, Pull and Branches

## Task
Today’s goal is to **work with a repository on GitHub**.

You will:
- Push your repository to GitHub
- Clone and pull it
- Create a branch

---

## Expected Output
By the end of today, you should have:

1. A markdown file named: `day-10-git-remote.md`
2. Screenshots: `github-repo.png`, `git-branch.png`

---

## Prerequisites
- Your `devops-day01` server, started (the public IP changes after a stop)
- Day 09 completed

---

## Guidelines

### Part 1: Connect Your Server to GitHub (15 minutes)
```bash
ssh-keygen -t ed25519 -C "you@example.com"    # press Enter for the defaults
cat ~/.ssh/id_ed25519.pub
```

Copy the output into GitHub → **Settings → SSH and GPG keys → New SSH key**.

```bash
ssh -T git@github.com
```

> Share only the `.pub` file. The other file is your private key.

---

### Part 2: Push (10 minutes)
Create an **empty** repository on GitHub named `devops-practice` (no README).

```bash
cd ~/devops-practice
git remote add origin git@github.com:<your-username>/devops-practice.git
git push -u origin main
```

---

### Part 3: Clone and Pull (15 minutes)
```bash
cd ~
git clone git@github.com:<your-username>/devops-practice.git second-copy
cd second-copy
echo "- git push, git pull" >> commands.md
git commit -am "Add git commands"
git push

cd ~/devops-practice
git pull
```

---

### Part 4: Create a Branch (15 minutes)
```bash
git switch -c feature/notes
echo "Branches keep new work separate" > notes.md
git add notes.md
git commit -m "Add branch notes"
git push -u origin feature/notes
git switch main
ls                            # notes.md is not on main
```

> When you are done, **stop** your instance in the EC2 console.

---

## Documentation Template

Create your `day-10-git-remote.md` with this structure:

```markdown
# Day 10 – Git: Push, Pull and Branches

## Commands Used
[The commands and what each one did]

## Challenges Faced
[What went wrong and how you fixed it]

## What I Learned
- Difference between `clone` and `pull`:
- Why we work on branches:
- What `origin` means:
```

---

## Why This Matters for DevOps
Teams never work only on one laptop. Push, pull and branches are how work is shared and reviewed.

---

## Submission
1. Clone your fork of this repository (only the first time) and open it
2. Add your `day-10-git-remote.md` and screenshots to the `day-10/` folder
3. Run:

```bash
git pull
git add day-10
git commit -m "Add Day 10 submission"
git push
```

Hide IP addresses and account details in your screenshots.

---

## Learn in Public
Share your Day 10 progress on LinkedIn:

- Share your GitHub repository link
- Mention one challenge you faced

Use hashtags:
```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
