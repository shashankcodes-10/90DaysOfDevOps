# Day 10 – Git: Push, Pull and Branches

## Task
Today your code goes to GitHub.

---

## What To Do
Start your `devops-day01` server first. Its public IP will have changed.

1. **Connect your server to GitHub.** Create a key, then add it under **Settings → SSH and GPG keys** on GitHub. Share only the `.pub` file.

```bash
ssh-keygen -t ed25519 -C "you@example.com"    # press Enter for the defaults
cat ~/.ssh/id_ed25519.pub
```

```bash
ssh -T git@github.com
```

2. **Push.** First create an empty repository named `devops-practice` (no README).

```bash
cd ~/devops-practice
git remote add origin git@github.com:<your-username>/devops-practice.git
git push -u origin main
```

3. **Clone it, change something, and pull it back.**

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

4. **Create a branch.** Notice that `notes.md` is not on `main`.

```bash
git switch -c feature/notes
echo "Branches keep new work separate" > notes.md
git add notes.md
git commit -m "Add branch notes"
git push -u origin feature/notes
git switch main
ls                            # notes.md is not on main
```

When you finish, **stop** your server.

---

## Submission
Clone your fork first if you haven't. Add `day-10-git-remote.md` with 3 things you learned, plus these screenshots: `github-repo.png`, `git-branch.png`, to `day-10/` in your fork. Then run:

```bash
git pull
git add day-10
git commit -m "Add Day 10 submission"
git push
```

Hide IP addresses and account details in screenshots.

---

## Learn in Public
Post 2–3 lines on LinkedIn about pushing your first repository, and add the link.

```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
