# Day 05 – Users, Groups and Processes

## Task
Today you add people to your server and stop a running program.

---

## What To Do
Start your `devops-day01` server first. Its public IP will have changed.

1. **Add a user and a group.**

```bash
sudo adduser devuser          # set a password, press Enter for the other questions
sudo groupadd devteam
sudo usermod -aG devteam devuser
id devuser                    # check the groups
```

2. **Find a process and stop it.** Replace `<PID>` with the number you find. Use `kill -9` only if `kill` does not work.

```bash
sleep 600 &                   # start a long process in the background
ps aux | grep sleep           # find its PID
kill <PID>                    # stop it
ps aux | grep sleep           # check that it is gone
top                           # live view, press q to quit
```

3. **Clean up.**

```bash
sudo deluser --remove-home devuser
sudo groupdel devteam
```

When you finish, **stop** your server.

---

## Submission
In your fork, open `day-05/` and click **Add file → Upload files**. Upload `day-05-users-processes.md` with 3 things you learned, plus these screenshots: `user-group.png`, `process-stop.png`.

Hide IP addresses and account details in screenshots.

---

## Learn in Public
Post 2–3 lines on LinkedIn about how you found and stopped a process.

```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
