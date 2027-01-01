# Day 05 – Users, Groups and Processes

## Task
Today’s goal is to **manage who uses a server and what runs on it**.

You will:
- Add a user and a group
- Find a running process
- Stop it

---

## Expected Output
By the end of today, you should have:

1. A markdown file named: `day-05-users-processes.md`
2. Screenshots: `user-group.png`, `process-stop.png`

---

## Prerequisites
- Your `devops-day01` server, started (the public IP changes after a stop)
- Day 04 completed

---

## Guidelines

### Part 1: Add a User and a Group (20 minutes)
```bash
sudo adduser devuser          # set a password, press Enter for the other questions
sudo groupadd devteam
sudo usermod -aG devteam devuser
id devuser                    # check the groups
```

---

### Part 2: Find and Stop a Process (20 minutes)
```bash
sleep 600 &                   # start a long process in the background
ps aux | grep sleep           # find its PID
kill <PID>                    # stop it
ps aux | grep sleep           # check that it is gone
top                           # live view, press q to quit
```

`kill` asks a process to stop. `kill -9` forces it, so use it only when `kill` does not work.

---

### Part 3: Clean Up (5 minutes)
```bash
sudo deluser --remove-home devuser
sudo groupdel devteam
```

> When you are done, **stop** your instance in the EC2 console.

---

## Documentation Template

Create your `day-05-users-processes.md` with this structure:

```markdown
# Day 05 – Users, Groups and Processes

## Commands Used
[The commands and what each one did]

## Challenges Faced
[What went wrong and how you fixed it]

## What I Learned
- What a group is used for:
- What a PID is:
- Difference between `kill` and `kill -9`:
```

---

## Why This Matters for DevOps
Teams share servers. You must give people the right access, and stop a process that is eating CPU or memory.

---

## Submission
1. Open your fork of this repository on GitHub and go to `day-05/`
2. Click **Add file → Upload files**
3. Upload `day-05-users-processes.md` and your screenshots
4. Click **Commit changes**

Hide IP addresses and account details in your screenshots.

---

## Learn in Public
Share your Day 05 progress on LinkedIn:

- Share how you found and stopped a process
- Mention one challenge you faced

Use hashtags:
```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
