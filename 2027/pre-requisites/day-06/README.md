# Day 06 – DNS and HTTP

## Task
Today you see what happens when you open a website.

---

## What To Do
Start your `devops-day01` server first. Its public IP will have changed.

1. **Look up DNS**, which turns a name into an IP address.

```bash
dig google.com
dig google.com +short
dig google.com MX +short     # mail servers
dig github.com NS +short     # name servers
```

2. **Read HTTP status codes.**

```bash
curl -I https://github.com
curl -I http://github.com
curl -I https://github.com/this-page-does-not-exist-12345
curl -s -o /dev/null -w "%{http_code}\n" https://google.com
```

3. **Write what each code means:** `200`, `301`, `403`, `404`, `500`, `502`.

When you finish, **stop** your server.

---

## Submission
In your fork, open `day-06/` and click **Add file → Upload files**. Upload `day-06-dns-http.md` with 3 things you learned, plus these screenshots: `dig-output.png`, `curl-status.png`.

Hide IP addresses and account details in screenshots.

---

## Learn in Public
Post 2–3 lines on LinkedIn about one status code and what it means.

```
#TayyariJeetKi 
#DevOpsKaJosh
#TrainWithShubham
```

Happy Learning
**TrainWithShubham**
