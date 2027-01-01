# Day 04 – Permissions and Ownership

## Task
Today’s goal is to **control who can read, change and run a file**.

You will:
- Read the permissions of a file
- Change them with `chmod`
- Change the owner with `chown`

---

## Expected Output
By the end of today, you should have:

1. A markdown file named: `day-04-permissions.md`
2. Screenshots: `chmod-practice.png`, `chown-practice.png`

---

## Prerequisites
- Your `devops-day01` server, started (the public IP changes after a stop)
- Day 03 completed

---

## Guidelines

### Part 1: Read Permissions (10 minutes)
```bash
echo 'echo "Hello from my script"' > hello.sh
echo "secret notes" > notes.txt
ls -l
```

In `-rw-rw-r--`, the three groups are for the **owner**, the **group** and **others**. `r` is read (4), `w` is write (2), `x` is execute (1).

---

### Part 2: Change Permissions (20 minutes)
```bash
./hello.sh            # fails: no execute permission
chmod +x hello.sh
./hello.sh            # works now
chmod 600 notes.txt   # only the owner can read and write
chmod 755 hello.sh    # owner: all, others: read and run
ls -l
```

---

### Part 3: Change Ownership (15 minutes)
```bash
sudo chown root:root notes.txt
ls -l notes.txt
cat notes.txt                       # permission denied
sudo chown ubuntu:ubuntu notes.txt
cat notes.txt                       # works again
```

> When you are done, **stop** your instance in the EC2 console.

---

## Documentation Template

Create your `day-04-permissions.md` with this structure:

```markdown
# Day 04 – Permissions and Ownership

## Commands Used
[The commands and what each one did]

## Challenges Faced
[What went wrong and how you fixed it]

## What I Learned
- What `755` and `600` mean:
- Why a script needs execute permission:
- Why `chmod 777` is a bad idea:
```

---

## Why This Matters for DevOps
Wrong permissions are a common reason for failed deployments, and open permissions are a security risk.

---

## Submission
1. Open your fork of this repository on GitHub and go to `day-04/`
2. Click **Add file → Upload files**
3. Upload `day-04-permissions.md` and your screenshots
4. Click **Commit changes**

Hide IP addresses and account details in your screenshots.

---

## Learn in Public
Share your Day 04 progress on LinkedIn:

- Explain `chmod 755` in your own words
- Mention one challenge you faced

Use hashtags:
```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
