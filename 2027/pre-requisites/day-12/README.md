# Day 12 – Docker Hub: Use Ready-made Images

## Task
Today’s goal is to **run software from Docker Hub without installing it**.

You will:
- Find official images on Docker Hub
- Run redis and httpd with fixed tags

---

## Expected Output
By the end of today, you should have:

1. A markdown file named: `day-12-docker-hub.md`
2. Screenshots: `redis-ping.png`, `httpd-page.png`

---

## Prerequisites
- Your `devops-day01` server, started (the public IP changes after a stop)
- Day 11 completed

---

## Guidelines

### Part 1: Explore Docker Hub (10 minutes)
Open [hub.docker.com](https://hub.docker.com), search for `redis` and `httpd`, and check for the **Docker Official Image** badge. Look at the **Tags** tab.

A tag is a version of an image. Without a tag you get `latest`, which can change at any time.

---

### Part 2: Run Redis (20 minutes)
```bash
docker run -d --name cache redis:8.2
docker exec -it cache redis-cli
```

Inside redis, run:

```text
PING
SET course devops
GET course
exit
```

---

### Part 3: Run httpd (15 minutes)
```bash
docker run -d --name apache -p 8080:80 httpd:2.4
curl http://localhost:8080
docker images
```

---

### Part 4: Clean Up (5 minutes)
```bash
docker rm -f cache apache
```

> When you are done, **stop** your instance in the EC2 console.

---

## Documentation Template

Create your `day-12-docker-hub.md` with this structure:

```markdown
# Day 12 – Docker Hub: Use Ready-made Images

## Commands Used
[The commands and what each one did]

## Challenges Faced
[What went wrong and how you fixed it]

## What I Learned
- What Docker Hub is:
- Why a fixed tag is better than `latest`:
- How to check that an image can be trusted:
```

---

## Why This Matters for DevOps
Databases, caches and web servers are often run from ready-made images. Fixed tags keep deployments predictable.

---

## Submission
1. Clone your fork of this repository (only the first time) and open it
2. Add your `day-12-docker-hub.md` and screenshots to the `day-12/` folder
3. Run:

```bash
git pull
git add day-12
git commit -m "Add Day 12 submission"
git push
```

Hide IP addresses and account details in your screenshots.

---

## Learn in Public
Share your Day 12 progress on LinkedIn:

- Share which image you ran and which tag you used
- Mention one challenge you faced

Use hashtags:
```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
