# Day 03 – Files and Directories

## Task
Today’s goal is to **move around Linux and manage files without a mouse**.

You will:
- Create folders and files
- Copy, move and rename them
- Delete them safely

---

## Expected Output
By the end of today, you should have:

1. A markdown file named: `day-03-files.md`
2. Screenshots: `files-practice.png`

---

## Prerequisites
- Your `devops-day01` server, started (the public IP changes after a stop)
- Day 02 completed

---

## Guidelines

### Part 1: Move Around (10 minutes)
```bash
pwd        # where you are
ls -la     # everything here, including hidden files
cd /etc    # go to a folder
cd ~       # back to your home folder
```

---

### Part 2: Create and Write (15 minutes)
```bash
mkdir -p project/notes project/backup
cd project
touch notes/day03.txt
echo "I am learning Linux" > notes/day03.txt
echo "This is a second line" >> notes/day03.txt
cat notes/day03.txt
```

`>` replaces the file content. `>>` adds to the end.

---

### Part 3: Copy, Move and Delete (20 minutes)
```bash
cp notes/day03.txt backup/
mv backup/day03.txt backup/day03-copy.txt
ls -R
rm backup/day03-copy.txt
rmdir backup
```

> Linux has no recycle bin. Read the path twice before you run `rm`, especially `rm -r`.

> When you are done, **stop** your instance in the EC2 console.

---

## Documentation Template

Create your `day-03-files.md` with this structure:

```markdown
# Day 03 – Files and Directories

## Commands Used
[The commands and what each one did]

## Challenges Faced
[What went wrong and how you fixed it]

## What I Learned
- Difference between `cp` and `mv`:
- Difference between `>` and `>>`:
- When you would use `rm -r`:
```

---

## Why This Matters for DevOps
On a server there is no file explorer. Config files, logs and deployments are all handled with these commands.

---

## Submission
1. Open your fork of this repository on GitHub and go to `day-03/`
2. Click **Add file → Upload files**
3. Upload `day-03-files.md` and your screenshots
4. Click **Commit changes**

Hide IP addresses and account details in your screenshots.

---

## Learn in Public
Share your Day 03 progress on LinkedIn:

- Share three file commands you practised
- Mention one challenge you faced

Use hashtags:
```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
