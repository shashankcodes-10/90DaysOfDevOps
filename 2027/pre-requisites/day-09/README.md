# Day 09 – Docker: Images and Containers

## Task
Today’s goal is to **run your first application in a container**.

You will:
- Install Docker
- Run nginx in a container
- Stop and remove it

---

## Expected Output
By the end of today, you should have:

1. A markdown file named: `day-09-docker.md`
2. Screenshots: `docker-ps.png`, `docker-curl.png`

---

## Prerequisites
- Your `devops-day01` server, started (the public IP changes after a stop)
- Day 08 completed

---

## Guidelines

### Part 1: Install Docker (15 minutes)
```bash
sudo apt update
sudo apt install docker.io -y
sudo usermod -aG docker ubuntu
newgrp docker                 # apply the group change
```

Then continue:

```bash
docker --version
docker run hello-world
```

---

### Part 2: Run nginx (20 minutes)
An **image** is the package. A **container** is a running copy of that image.

```bash
docker pull nginx
docker images
docker run -d --name web nginx
docker ps
IP=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web)
curl http://$IP
docker logs web
```

---

### Part 3: Stop and Remove (10 minutes)
```bash
docker stop web
docker ps -a
docker rm web
```

> When you are done, **stop** your instance in the EC2 console.

---

## Documentation Template

Create your `day-09-docker.md` with this structure:

```markdown
# Day 09 – Docker: Images and Containers

## Commands Used
[The commands and what each one did]

## Challenges Faced
[What went wrong and how you fixed it]

## What I Learned
- Difference between an image and a container:
- What `-d` does:
- Difference between `docker ps` and `docker ps -a`:
```

---

## Why This Matters for DevOps
Containers let an application run the same way on every machine. Kubernetes and most CI/CD pipelines are built around them.

---

## Submission
1. Open your fork of this repository on GitHub and go to `day-09/`
2. Click **Add file → Upload files**
3. Upload `day-09-docker.md` and your screenshots
4. Click **Commit changes**

Hide IP addresses and account details in your screenshots.

---

## Learn in Public
Share your Day 09 progress on LinkedIn:

- Explain image and container in your own words
- Mention one challenge you faced

Use hashtags:
```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
