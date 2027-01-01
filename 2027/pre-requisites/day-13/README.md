# Day 13 – Mini Project: A Web Page in Docker, Code on GitHub

## Task
Today’s goal is to **put Git and Docker together in one small project**.

You will:
- Create your own web page
- Serve it with nginx in Docker
- Merge it through a pull request

---

## Expected Output
By the end of today, you should have:

1. A markdown file named: `day-13-mini-project.md`
2. Screenshots: `pull-request.png`, `my-page.png`

---

## Prerequisites
- Your `devops-day01` server, started (the public IP changes after a stop)
- Day 12 completed

---

## Guidelines

### Part 1: Create the Repository (10 minutes)
On GitHub, create a repository named `my-web-page` **with a README**.

```bash
cd ~
git clone git@github.com:<your-username>/my-web-page.git
cd my-web-page
git switch -c feature/home-page
```

---

### Part 2: Build Your Page (20 minutes)
```bash
mkdir site
nano site/index.html          # save with Ctrl+O, exit with Ctrl+X
```

Add your name, what you are learning and a few lines about yourself.

```bash
docker run -d --name mypage -p 8080:80 -v "$PWD/site":/usr/share/nginx/html:ro nginx:1.28
```

Open `http://<your-public-ip>:8080`.

---

### Part 3: Open and Merge a Pull Request (15 minutes)
```bash
git add site
git commit -m "Add home page"
git push -u origin feature/home-page
```

On GitHub click **Compare & pull request**, describe your change, create it and **Merge**.

```bash
git switch main
git pull
docker rm -f mypage
```

---

### Part 4: Write the README (10 minutes)
Add to the `README.md` of `my-web-page`: what the project is and the command to run it. Commit and push it.

> When you are done, **stop** your instance in the EC2 console.

---

## Documentation Template

Create your `day-13-mini-project.md` with this structure:

```markdown
# Day 13 – Mini Project: A Web Page in Docker, Code on GitHub

## Commands Used
[The commands and what each one did]

## Challenges Faced
[What went wrong and how you fixed it]

## What I Learned
- What a pull request is for:
- Why the folder was mounted with `:ro`:
- The full path from your code to the browser:
```

---

## Why This Matters for DevOps
This is a small version of the real workflow: write code on a branch, review it, merge it and run it in a container.

---

## Submission
1. Clone your fork of this repository (only the first time) and open it
2. Add your `day-13-mini-project.md` and screenshots to the `day-13/` folder
3. Run:

```bash
git pull
git add day-13
git commit -m "Add Day 13 submission"
git push
```

Hide IP addresses and account details in your screenshots.

---

## Learn in Public
Share your Day 13 progress on LinkedIn:

- Share your repository link and a screenshot of your page
- Mention one challenge you faced

Use hashtags:
```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
