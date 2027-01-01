# Day 11 – Docker: Ports and Volumes

## Task
Today you open a container in the browser and keep its data safe.

---

## What To Do
Start your `devops-day01` server first. Its public IP will have changed.

1. **Open port 8080** (Custom TCP, Anywhere-IPv4) in your security group, run nginx and visit `http://<your-public-ip>:8080`.

```bash
docker run -d --name web -p 8080:80 nginx:1.28
docker ps
```

2. **Save a page in a volume.** Refresh the browser to see it.

```bash
docker rm -f web
docker volume create webdata
docker run -d --name web -p 8080:80 -v webdata:/usr/share/nginx/html nginx:1.28
docker exec web sh -c 'echo "<h1>Saved in a volume</h1>" > /usr/share/nginx/html/index.html'
```

3. **Delete the container, make a new one** and check your page is still there.

```bash
docker rm -f web
docker run -d --name web -p 8080:80 -v webdata:/usr/share/nginx/html nginx:1.28
curl http://localhost:8080
```

4. **Clean up.**

```bash
docker rm -f web
docker volume rm webdata
```

When you finish, **stop** your server.

---

## Submission
Add `day-11-ports-volumes.md` with 3 things you learned, plus these screenshots: `browser-container.png`, `volume-data.png`, to `day-11/` in your fork. Then run:

```bash
git pull
git add day-11
git commit -m "Add Day 11 submission"
git push
```

Hide IP addresses and account details in screenshots.

---

## Learn in Public
Post 2–3 lines on LinkedIn about what happened to your data after deleting the container.

```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
