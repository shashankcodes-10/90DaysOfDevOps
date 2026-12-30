# Day 01 – Accounts and Your First Linux Server

## Task
Today’s goal is to **create your accounts and log in to your own Linux server**.

You will:
- Create a GitHub account
- Create an AWS account and secure it
- Launch an EC2 instance (a virtual server in AWS)
- Connect to it from your laptop over SSH

You will use these accounts and this server again in the coming days.

---

## Expected Output
By the end of today, you should have:

1. A markdown file named: `day-01-first-server.md`
2. Screenshots showing:
   - Your GitHub profile
   - Your EC2 instance in the **Running** state
   - Your terminal connected to the server over SSH

---

## Prerequisites
- A laptop with internet
- An email address and a phone number
- A payment card (AWS asks for one at sign-up)
- A Linux terminal (on Windows, use Git Bash)

---

## Guidelines

### Part 1: Create Your GitHub Account (10 minutes)
1. Sign up at [github.com/signup](https://github.com/signup)
2. Pick a professional username, because recruiters will see it
3. Verify your email
4. Turn on two-factor authentication under **Settings → Password and authentication**

---

### Part 2: Create and Secure Your AWS Account (25 minutes)
1. Sign up at [aws.amazon.com/free](https://aws.amazon.com/free/) and choose the **Free plan**
2. Turn on **MFA** for the root user (click your account name → **Security credentials**)
3. Open **Billing and Cost Management → Budgets** and create a budget using the **Zero spend budget** template

> New accounts get free credits for a limited time. The Free plan ends after 6 months or when the credits are used up, whichever comes first. If you already had an AWS account, you will not get these credits, so be extra careful about charges.

---

### Part 3: Launch Your First EC2 Instance (15 minutes)
Select the **Mumbai (ap-south-1)** region (top right), open **EC2** and click **Launch instance**.

| Setting | What to choose |
|---------|----------------|
| Name | `devops-day01` |
| OS image | Ubuntu Server LTS (marked **Free tier eligible**) |
| Instance type | `t3.micro` (check that it is marked **Free tier eligible**) |
| Key pair | Create new → name `devops-key`, type RSA, format `.pem` |
| Network | Allow SSH traffic from **My IP** |
| Storage | Keep the default |

Click **Launch instance** and wait until the state shows **Running**.

> The `.pem` file downloads only once. Keep it safe. **Never upload it to GitHub or share it with anyone.**

---

### Part 4: Connect Over SSH (20 minutes)
Copy the **Public IPv4 address** of your instance. Open a terminal and go to the folder where the key was downloaded.

```bash
cd Downloads
```

Make the key readable only by you.

```bash
chmod 400 devops-key.pem
```

Connect to the server:

```bash
ssh -i devops-key.pem ubuntu@<your-public-ip>
```

Type `yes` when asked about the fingerprint.

**Once you are inside, run these:**

```bash
whoami          # which user you are
hostname        # name of the server
cat /etc/os-release   # which Linux you are using
uptime          # how long it has been running
exit            # leave the server
```

---

### Part 5: Stop Your Server (2 minutes)
In the EC2 console, select your instance → **Instance state → Stop instance**.

- **Stop** keeps your server for later days. **Terminate** deletes it.
- A stopped server still has a disk, which uses a small amount of credit.
- The public IP changes when you start it again.

---

## If SSH Does Not Connect
| Error | What to check |
|-------|---------------|
| `Connection timed out` | The instance is running, you copied the public IP, and the security group allows port 22 from your **current** IP |
| `Permission denied (publickey)` | The username is `ubuntu` and you are using the correct `.pem` file |
| `No such file or directory` | You are in the folder that contains the key |

---

## Documentation Template

Create your `day-01-first-server.md` with this structure:

```markdown
# Day 01 – My First Linux Server

## My Accounts
- GitHub profile link:
- AWS account created with MFA and budget: Yes / No

## My Server
- Region:
- OS:
- Instance type:

## Commands Used
[List the commands and what each one showed]

## Challenges Faced
[What went wrong and how you fixed it]

## What I Learned
[3 points in your own words]
```

---

## Resources
You may refer to:

- [Get started with Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)
- [Connect to your Linux instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-to-linux-instance.html)
- [AWS Free Tier](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier.html)

---

## Why This Matters for DevOps
Most DevOps work happens on remote Linux servers.

If you can launch a server and connect to it safely, you can:
- Deploy applications
- Check logs and fix problems
- Practise every tool that comes later

Securing your account and watching your costs are habits you will need on real jobs too.

---

## Submission
You have not learned Git commands yet, so do this from the GitHub website.

1. **Fork** this repository
2. In your fork, open the `day-01/` folder
3. Click **Add file → Upload files**
4. Upload `day-01-first-server.md` and your screenshots (`github-profile.png`, `ec2-running.png`, `ssh-connection.png`)
5. Click **Commit changes**

Before uploading, hide your AWS account ID and IP addresses in the screenshots. Do **not** upload your `.pem` file.

---

## Learn in Public
Share your Day 01 progress on LinkedIn:

- Post 2–3 lines on launching your first Linux server
- Mention one challenge you faced
- Optional: screenshot of your terminal (hide your IP)

Use hashtags:
```
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
