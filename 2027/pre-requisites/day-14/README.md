# Day 14 – Run Your Project on a Server

## Task
Today you run your project on a brand new server, using only what is on GitHub.

---

## What To Do
1. **Launch a new server** like on Day 01, named `devops-day14`. Allow SSH from **My IP** and port **8080** from **Anywhere-IPv4**, then connect.

2. **Install Docker and Git.**

```bash
sudo apt update
sudo apt install docker.io git -y
sudo usermod -aG docker ubuntu
newgrp docker                 # apply the group change
```

3. **Clone and run your project**, then open `http://<your-public-ip>:8080` on your phone too.

```bash
git clone https://github.com/<your-username>/my-web-page.git
cd my-web-page
docker run -d --name mypage --restart unless-stopped -p 8080:80 -v "$PWD/site":/usr/share/nginx/html:ro nginx:1.28
docker ps
curl http://localhost:8080
```

4. **Restart the server.** Connect again and check with `docker ps` that your app came back.

```bash
sudo reboot
```

Take your screenshots, then **terminate** `devops-day14`. Keep `devops-day01` stopped.

---

## Submission
Add `day-14-deploy.md` with 3 things you learned, plus these screenshots: `server-docker-ps.png`, `live-page.png`, to `day-14/` in your fork. Then run:

```bash
git pull
git add day-14
git commit -m "Add Day 14 submission"
git push
```

Hide IP addresses and account details in screenshots.

---

## Learn in Public
Post 2–3 lines on LinkedIn about getting your first project live (hide the IP).

```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
