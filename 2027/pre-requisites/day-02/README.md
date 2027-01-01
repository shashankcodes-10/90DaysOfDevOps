# Day 02 – Networking: IP, Subnets and Ports

## Task
Today’s goal is to **understand how machines find each other on a network**.

You will:
- Check the private and public IP of your server
- Work out the size of a few subnets
- List the ports your server is listening on

---

## Expected Output
By the end of today, you should have:

1. A markdown file named: `day-02-networking.md`
2. Screenshots: `ip-check.png`, `open-ports.png`

---

## Prerequisites
- Your `devops-day01` server, started (the public IP changes after a stop)
- Day 01 completed

---

## Guidelines

### Part 1: Check Your IP (15 minutes)
```bash
ip addr                              # private IP (look for 10.x or 172.x)
curl https://checkip.amazonaws.com   # public IP
```

A **private IP** works only inside your network. A **public IP** can be reached from the internet.

---

### Part 2: Work Out Subnets (25 minutes)
In `192.168.1.0/24`, the `/24` means the first 24 bits are the network part. The remaining 8 bits give 256 addresses, of which 254 are usable.

Fill this table by hand:

| CIDR | Total addresses | Usable hosts |
|------|-----------------|--------------|
| /24 | 256 | 254 |
| /25 | | |
| /26 | | |
| /28 | | |

> AWS reserves 5 addresses in every subnet, not 2. A `/24` subnet in AWS has 251 usable addresses.

---

### Part 3: List Open Ports (15 minutes)
```bash
sudo ss -tulpn
```

Find the port used by SSH. Then write what normally runs on ports `22`, `80`, `443` and `3306`.

> When you are done, **stop** your instance in the EC2 console.

---

## Documentation Template

Create your `day-02-networking.md` with this structure:

```markdown
# Day 02 – Networking: IP, Subnets and Ports

## Commands Used
[The commands and what each one did]

## Challenges Faced
[What went wrong and how you fixed it]

## What I Learned
- Difference between private and public IP:
- What the number after `/` means:
- Why a port is needed along with an IP:
```

---

## Why This Matters for DevOps
Almost every production problem has a network side. To check why an app is not reachable, you need to know its IP, subnet and port.

---

## Submission
1. Open your fork of this repository on GitHub and go to `day-02/`
2. Click **Add file → Upload files**
3. Upload `day-02-networking.md` and your screenshots
4. Click **Commit changes**

Hide IP addresses and account details in your screenshots.

---

## Learn in Public
Share your Day 02 progress on LinkedIn:

- Share one thing you understood about subnets or ports
- Mention one challenge you faced

Use hashtags:
```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
