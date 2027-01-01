# Day 07 – Your First Web Server

## Task
Today your server shows a web page to the world.

---

## What To Do
Start your `devops-day01` server first. Its public IP will have changed.

1. **Install nginx**, a web server. Press `q` to leave the status screen.

```bash
sudo apt update
sudo apt install nginx -y
systemctl status nginx        # press q to quit
curl -I http://localhost
```

2. **Open port 80.** In your instance's security group, add **HTTP**, source **Anywhere-IPv4**. Then visit `http://<your-public-ip>`.

3. **Make the page yours** and refresh.

```bash
echo "<h1>Hello from <your name>'s server</h1>" | sudo tee /var/www/html/index.html
```

4. **Check who visited.**

```bash
sudo tail -n 10 /var/log/nginx/access.log
```

When you finish, **stop** your server.

---

## Submission
In your fork, open `day-07/` and click **Add file → Upload files**. Upload `day-07-web-server.md` with 3 things you learned, plus these screenshots: `nginx-status.png`, `nginx-page.png`.

Hide IP addresses and account details in screenshots.

---

## Learn in Public
Post 2–3 lines on LinkedIn about your first web page (hide the IP).

```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
