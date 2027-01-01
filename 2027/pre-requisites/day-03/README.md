# Day 03 – Files and Directories

## Task
Today you handle files and folders without a mouse.

---

## What To Do
Start your `devops-day01` server first. Its public IP will have changed.

1. **Move around.**

```bash
pwd        # where you are
ls -la     # everything here, including hidden files
cd /etc    # go to a folder
cd ~       # back to your home folder
```

2. **Create and write.** `>` replaces what's in a file, `>>` adds to it.

```bash
mkdir -p project/notes project/backup
cd project
touch notes/day03.txt
echo "I am learning Linux" > notes/day03.txt
echo "This is a second line" >> notes/day03.txt
cat notes/day03.txt
```

3. **Copy, move and delete.**

```bash
cp notes/day03.txt backup/
mv backup/day03.txt backup/day03-copy.txt
ls -R
rm backup/day03-copy.txt
rmdir backup
```

> Linux has no recycle bin. Check the path before you run `rm`.

When you finish, **stop** your server.

---

## Submission
In your fork, open `day-03/` and click **Add file → Upload files**. Upload `day-03-files.md` with 3 things you learned, plus these screenshots: `files-practice.png`.

Hide IP addresses and account details in screenshots.

---

## Learn in Public
Post 2–3 lines on LinkedIn about the file commands you practised.

```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
