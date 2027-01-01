# Day 13 – Mini Project: A Web Page in Docker, Code on GitHub

## Task
Today you build a small project: your own web page in Docker, with the code on GitHub.

---

## What To Do
Start your `devops-day01` server first. Its public IP will have changed.

1. **Create a repository** named `my-web-page` with a README, then clone it and make a branch.

```bash
cd ~
git clone git@github.com:<your-username>/my-web-page.git
cd my-web-page
git switch -c feature/home-page
```

2. **Write your page** in `site/index.html`: your name and what you are learning. Save with `Ctrl+O`, exit with `Ctrl+X`.

```bash
mkdir site
nano site/index.html          # save with Ctrl+O, exit with Ctrl+X
```

3. **Run it** and visit `http://<your-public-ip>:8080`.

```bash
docker run -d --name mypage -p 8080:80 -v "$PWD/site":/usr/share/nginx/html:ro nginx:1.28
```

4. **Push your branch**, open a pull request on GitHub and merge it.

```bash
git add site
git commit -m "Add home page"
git push -u origin feature/home-page
```

5. **Update your local copy** and remove the container.

```bash
git switch main
git pull
docker rm -f mypage
```

6. **Finish the README:** what the project is and how to run it. Commit and push.

When you finish, **stop** your server.

---

## Submission
Add `day-13-mini-project.md` with 3 things you learned, plus these screenshots: `pull-request.png`, `my-page.png`, to `day-13/` in your fork. Then run:

```bash
git pull
git add day-13
git commit -m "Add Day 13 submission"
git push
```

Hide IP addresses and account details in screenshots.

---

## Learn in Public
Post 2–3 lines on LinkedIn about your mini project, with the repository link and a screenshot.

```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
