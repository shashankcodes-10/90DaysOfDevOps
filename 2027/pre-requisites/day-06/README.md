# Day 06 – DNS and HTTP

## Task
Today’s goal is to **understand what happens when you open a website**.

You will:
- Look up DNS records with `dig`
- Read HTTP status codes with `curl`

---

## Expected Output
By the end of today, you should have:

1. A markdown file named: `day-06-dns-http.md`
2. Screenshots: `dig-output.png`, `curl-status.png`

---

## Prerequisites
- Your `devops-day01` server, started (the public IP changes after a stop)
- Day 05 completed

---

## Guidelines

### Part 1: Look Up DNS (20 minutes)
DNS turns a name like `google.com` into an IP address.

```bash
dig google.com
dig google.com +short
dig google.com MX +short     # mail servers
dig github.com NS +short     # name servers
```

---

### Part 2: Read HTTP Status Codes (20 minutes)
```bash
curl -I https://github.com
curl -I http://github.com
curl -I https://github.com/this-page-does-not-exist-12345
curl -s -o /dev/null -w "%{http_code}\n" https://google.com
```

---

### Part 3: Note the Meaning (10 minutes)
| Code | What it means |
|------|---------------|
| 200 | |
| 301 | |
| 403 | |
| 404 | |
| 500 | |
| 502 | |

> When you are done, **stop** your instance in the EC2 console.

---

## Documentation Template

Create your `day-06-dns-http.md` with this structure:

```markdown
# Day 06 – DNS and HTTP

## Commands Used
[The commands and what each one did]

## Challenges Faced
[What went wrong and how you fixed it]

## What I Learned
- What DNS does:
- Meaning of 2xx, 3xx, 4xx and 5xx:
- Difference between HTTP and HTTPS:
```

---

## Why This Matters for DevOps
When a site is down, `dig` and `curl` tell you whether the problem is the name, the network or the application.

---

## Submission
1. Open your fork of this repository on GitHub and go to `day-06/`
2. Click **Add file → Upload files**
3. Upload `day-06-dns-http.md` and your screenshots
4. Click **Commit changes**

Hide IP addresses and account details in your screenshots.

---

## Learn in Public
Share your Day 06 progress on LinkedIn:

- Share one status code and what it means
- Mention one challenge you faced

Use hashtags:
```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
