# Day 11 – Docker: Ports and Volumes

## Task
Today’s goal is to **open a container in the browser and keep its data safe**.

You will:
- Publish a container port
- Store data in a volume
- Delete the container and check the data is still there

---

## Expected Output
By the end of today, you should have:

1. A markdown file named: `day-11-ports-volumes.md`
2. Screenshots: `browser-container.png`, `volume-data.png`

---

## Prerequisites
- Your `devops-day01` server, started (the public IP changes after a stop)
- Day 10 completed

---

## Guidelines

### Part 1: Publish a Port (20 minutes)
In your security group, add a **Custom TCP** rule for port **8080**, source **Anywhere-IPv4**.

```bash
docker run -d --name web -p 8080:80 nginx:1.28
docker ps
```

Open `http://<your-public-ip>:8080`. Here `8080` is the server port and `80` is the container port.

---

### Part 2: Keep Data in a Volume (25 minutes)
```bash
docker rm -f web
docker volume create webdata
docker run -d --name web -p 8080:80 -v webdata:/usr/share/nginx/html nginx:1.28
docker exec web sh -c 'echo "<h1>Saved in a volume</h1>" > /usr/share/nginx/html/index.html'
```

Refresh the browser. Now delete the container and create a new one:

```bash
docker rm -f web
docker run -d --name web -p 8080:80 -v webdata:/usr/share/nginx/html nginx:1.28
curl http://localhost:8080
```

---

### Part 3: Clean Up (5 minutes)
```bash
docker rm -f web
docker volume rm webdata
```

> When you are done, **stop** your instance in the EC2 console.

---

## Documentation Template

Create your `day-11-ports-volumes.md` with this structure:

```markdown
# Day 11 – Docker: Ports and Volumes

## Commands Used
[The commands and what each one did]

## Challenges Faced
[What went wrong and how you fixed it]

## What I Learned
- What `-p 8080:80` means:
- What happens to data when a container is removed:
- What a volume solves:
```

---

## Why This Matters for DevOps
Real applications must be reachable and must not lose data when a container is replaced.

---

## Submission
1. Clone your fork of this repository (only the first time) and open it
2. Add your `day-11-ports-volumes.md` and screenshots to the `day-11/` folder
3. Run:

```bash
git pull
git add day-11
git commit -m "Add Day 11 submission"
git push
```

Hide IP addresses and account details in your screenshots.

---

## Learn in Public
Share your Day 11 progress on LinkedIn:

- Share what happened to your data after removing the container
- Mention one challenge you faced

Use hashtags:
```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
