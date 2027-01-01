# Day 09 – Docker: Images and Containers

## Task
Today you run your first container. An image is the package, a container is that package running.

---

## What To Do
Start your `devops-day01` server first. Its public IP will have changed.

1. **Install Docker.**

```bash
sudo apt update
sudo apt install docker.io -y
sudo usermod -aG docker ubuntu
newgrp docker                 # apply the group change
```

When the new shell opens, continue:

```bash
docker --version
docker run hello-world
```

2. **Run nginx** and check that it answers.

```bash
docker pull nginx
docker images
docker run -d --name web nginx
docker ps
IP=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web)
curl http://$IP
docker logs web
```

3. **Stop and remove it.**

```bash
docker stop web
docker ps -a
docker rm web
```

When you finish, **stop** your server.

---

## Submission
In your fork, open `day-09/` and click **Add file → Upload files**. Upload `day-09-docker.md` with 3 things you learned, plus these screenshots: `docker-ps.png`, `docker-curl.png`.

Hide IP addresses and account details in screenshots.

---

## Learn in Public
Post 2–3 lines on LinkedIn about image vs container, in your own words.

```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
