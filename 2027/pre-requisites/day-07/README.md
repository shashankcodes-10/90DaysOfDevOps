# Day 07 – Your First Web Server

## Task
Today’s goal is to **serve a web page from your own server to the internet**.

You will:
- Install nginx
- Open port 80
- See your page in the browser

---

## Expected Output
By the end of today, you should have:

1. A markdown file named: `day-07-web-server.md`
2. Screenshots: `nginx-status.png`, `nginx-page.png`

---

## Prerequisites
- Your `devops-day01` server, started (the public IP changes after a stop)
- Day 06 completed

---

## Guidelines

### Part 1: Install nginx (10 minutes)
```bash
sudo apt update
sudo apt install nginx -y
systemctl status nginx        # press q to quit
curl -I http://localhost
```

---

### Part 2: Open Port 80 (10 minutes)
In the EC2 console, open your instance → **Security** → security group → **Edit inbound rules**. Add **HTTP**, port **80**, source **Anywhere-IPv4**.

Open `http://<your-public-ip>` in the browser. Use `http`, not `https`.

---

### Part 3: Make It Your Page (15 minutes)
```bash
echo "<h1>Hello from <your name>'s server</h1>" | sudo tee /var/www/html/index.html
```

Refresh the browser.

---

### Part 4: Check the Logs (10 minutes)
```bash
sudo tail -n 10 /var/log/nginx/access.log
```

> When you are done, **stop** your instance in the EC2 console.

---

## Documentation Template

Create your `day-07-web-server.md` with this structure:

```markdown
# Day 07 – Your First Web Server

## Commands Used
[The commands and what each one did]

## Challenges Faced
[What went wrong and how you fixed it]

## What I Learned
- What a web server does:
- Why the page did not open before the port was allowed:
- Where nginx keeps its logs:
```

---

## Why This Matters for DevOps
Deploying and checking a web server is daily DevOps work. nginx is also used as a reverse proxy and load balancer.

---

## Submission
1. Open your fork of this repository on GitHub and go to `day-07/`
2. Click **Add file → Upload files**
3. Upload `day-07-web-server.md` and your screenshots
4. Click **Commit changes**

Hide IP addresses and account details in your screenshots.

---

## Learn in Public
Share your Day 07 progress on LinkedIn:

- Share a screenshot of your first web page (hide the IP)
- Mention one challenge you faced

Use hashtags:
```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
