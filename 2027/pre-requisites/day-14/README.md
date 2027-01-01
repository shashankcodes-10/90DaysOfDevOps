# Day 14 – Run Your Project on a Server

## Task
Today’s goal is to **deploy your mini project on a fresh server using only what is on GitHub**.

You will:
- Launch a new EC2 server
- Install Docker and clone your project
- Run it and open it from the internet

---

## Expected Output
By the end of today, you should have:

1. A markdown file named: `day-14-deploy.md`
2. Screenshots: `server-docker-ps.png`, `live-page.png`

---

## Prerequisites
- Your `my-web-page` repository from Day 13

---

## Guidelines

### Part 1: Launch a Fresh Server (15 minutes)
Launch an instance like on Day 01, named `devops-day14`. Allow **SSH** from **My IP** and **Custom TCP 8080** from **Anywhere-IPv4**, then connect over SSH.

---

### Part 2: Set Up and Deploy (20 minutes)
```bash
sudo apt update
sudo apt install docker.io git -y
sudo usermod -aG docker ubuntu
newgrp docker                 # apply the group change
```

Then continue:

```bash
git clone https://github.com/<your-username>/my-web-page.git
cd my-web-page
docker run -d --name mypage --restart unless-stopped -p 8080:80 -v "$PWD/site":/usr/share/nginx/html:ro nginx:1.28
docker ps
curl http://localhost:8080
```

Open `http://<your-public-ip>:8080` and check it on your phone too.

---

### Part 3: Test a Restart (10 minutes)
```bash
sudo reboot
```

Wait a minute, connect again and run `docker ps`. Your container should be running.

---

### Part 4: Clean Up (5 minutes)
Take your screenshots, then **terminate** `devops-day14`. Keep `devops-day01` **stopped**.

---

## Documentation Template

Create your `day-14-deploy.md` with this structure:

```markdown
# Day 14 – Run Your Project on a Server

## Commands Used
[The commands and what each one did]

## Challenges Faced
[What went wrong and how you fixed it]

## What I Learned
- What you needed on a new server to run your project:
- What `--restart unless-stopped` does:
- What you would like to automate next:
```

---

## Why This Matters for DevOps
If a project runs on a new machine from GitHub alone, it can be deployed anywhere. Later tools automate exactly these steps.

---

## Submission
1. Clone your fork of this repository (only the first time) and open it
2. Add your `day-14-deploy.md` and screenshots to the `day-14/` folder
3. Run:

```bash
git pull
git add day-14
git commit -m "Add Day 14 submission"
git push
```

Hide IP addresses and account details in your screenshots.

---

## Learn in Public
Share your Day 14 progress on LinkedIn:

- Share that your first project is deployed, with a screenshot (hide the IP)
- Mention one challenge you faced

Use hashtags:
```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
