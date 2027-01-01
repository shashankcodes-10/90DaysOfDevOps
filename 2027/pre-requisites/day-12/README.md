# Day 12 – Docker Hub: Use Ready-made Images

## Task
Today you run ready-made software from Docker Hub.

---

## What To Do
Start your `devops-day01` server first. Its public IP will have changed.

1. **Visit [Docker Hub](https://hub.docker.com).** Find `redis` and `httpd`, look for the **Docker Official Image** badge and check their tags. A tag is a version, so don't rely on `latest`.

2. **Run Redis.**

```bash
docker run -d --name cache redis:8.2
docker exec -it cache redis-cli
```

Inside Redis, try:

```text
PING
SET course devops
GET course
exit
```

3. **Run httpd**, another web server.

```bash
docker run -d --name apache -p 8080:80 httpd:2.4
curl http://localhost:8080
docker images
```

4. **Clean up.**

```bash
docker rm -f cache apache
```

When you finish, **stop** your server.

---

## Submission
Add `day-12-docker-hub.md` with 3 things you learned, plus these screenshots: `redis-ping.png`, `httpd-page.png`, to `day-12/` in your fork. Then run:

```bash
git pull
git add day-12
git commit -m "Add Day 12 submission"
git push
```

Hide IP addresses and account details in screenshots.

---

## Learn in Public
Post 2–3 lines on LinkedIn about which image and tag you used.

```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
