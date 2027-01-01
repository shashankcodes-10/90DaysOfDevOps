# Day 04 – Permissions and Ownership

## Task
Today you decide who can read, change and run your files.

---

## What To Do
Start your `devops-day01` server first. Its public IP will have changed.

1. **Make two files and read their permissions.** `r` is read, `w` is write, `x` is run, for the owner, group and others.

```bash
echo 'echo "Hello from my script"' > hello.sh
echo "secret notes" > notes.txt
ls -l
```

2. **Change permissions.** The script fails first, then works.

```bash
./hello.sh            # fails: no execute permission
chmod +x hello.sh
./hello.sh            # works now
chmod 600 notes.txt   # only the owner can read and write
chmod 755 hello.sh    # owner: all, others: read and run
ls -l
```

3. **Change the owner** and see what happens.

```bash
sudo chown root:root notes.txt
ls -l notes.txt
cat notes.txt                       # permission denied
sudo chown ubuntu:ubuntu notes.txt
cat notes.txt                       # works again
```

When you finish, **stop** your server.

---

## Submission
In your fork, open `day-04/` and click **Add file → Upload files**. Upload `day-04-permissions.md` with 3 things you learned, plus these screenshots: `chmod-practice.png`, `chown-practice.png`.

Hide IP addresses and account details in screenshots.

---

## Learn in Public
Post 2–3 lines on LinkedIn about what `chmod 755` means, in your own words.

```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
