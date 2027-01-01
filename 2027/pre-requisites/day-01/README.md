# Day 01 – Your First Linux Server

## Task
Today you get your own Linux server on the internet and log in to it. We will keep using it in the coming days.

---

## What To Do
1. **GitHub:** [create an account](https://github.com/signup). Pick a username you would be happy to show a recruiter.
2. **AWS:** [create an account](https://aws.amazon.com/free/) on the **Free plan**. Turn on **MFA** and set a **Zero spend budget**, so charges don't surprise you.
3. **Server:** in the **Mumbai** region, launch an EC2 instance:
   - **Ubuntu** and `t3.micro` (both should say *Free tier eligible*)
   - A new key pair named `devops-key` (`.pem`)
   - Allow SSH from **My IP**
4. **Connect:** open a terminal where your key was downloaded (on Windows, use Git Bash).

```bash
chmod 400 devops-key.pem
ssh -i devops-key.pem ubuntu@<your-public-ip>
```

5. **Look around:** you are now inside your server.

```bash
whoami
cat /etc/os-release
uptime
exit
```

6. **Stop the server** from the EC2 console. Stop it, don't terminate it.

> Your `.pem` file is the key to your server. Never share it or upload it anywhere.

**Stuck on connecting?** Check that the server is running, the IP is correct and SSH is still allowed from your current IP.

---

## Submission
1. Fork this repository
2. In `day-01/`, click **Add file → Upload files**
3. Upload `day-01-first-server.md` with 3 things you learned, and a screenshot of your terminal connected to the server (hide the IP)

---

## Learn in Public
Post 2–3 lines on LinkedIn about your first server and one thing that confused you.

```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
