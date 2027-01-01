# Day 02 – Networking: IP, Subnets and Ports

## Task
Today you find out your server's IP addresses, practise subnets and see which ports are open.

---

## What To Do
Start your `devops-day01` server first. Its public IP will have changed.

1. **Check your IP.** The private one works inside your network, the public one from the internet.

```bash
ip addr                              # private IP (look for 10.x or 172.x)
curl https://checkip.amazonaws.com   # public IP
```

2. **Work out subnets by hand.** `/24` gives 256 addresses, 254 of them usable. Fill in the rest. (AWS keeps 5 per subnet, not 2.)

| CIDR | Total | Usable |
|------|-------|--------|
| /24 | 256 | 254 |
| /25 | | |
| /26 | | |
| /28 | | |

3. **See the open ports.** Find the one SSH uses, then note what usually runs on `22`, `80`, `443` and `3306`.

```bash
sudo ss -tulpn
```

When you finish, **stop** your server.

---

## Submission
In your fork, open `day-02/` and click **Add file → Upload files**. Upload `day-02-networking.md` with 3 things you learned, plus these screenshots: `ip-check.png`, `open-ports.png`.

Hide IP addresses and account details in screenshots.

---

## Learn in Public
Post 2–3 lines on LinkedIn about what you learned about IPs, subnets and ports.

```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
