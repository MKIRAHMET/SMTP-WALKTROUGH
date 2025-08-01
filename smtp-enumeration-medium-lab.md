# 📡 SMTP Enumeration Report — Medium Lab

**Target IP:** `10.x.86.x`  
**Objective:** Enumerate SMTP service for versioning and valid user enumeration.

---

## 🔍 Q1: SMTP Banner (Version Info)

We start with a basic Nmap scan to identify the banner of the SMTP service running on the target.

```bash
sudo nmap -sC -sV 10.x.86.x
```

### ✅ Result:
```
PORT   STATE SERVICE VERSION
25/tcp open  smtp    Postfix smtpd
|_smtp-commands: example.localdomain, PIPELINING, SIZE 10240000, VRFY, ETRN, STARTTLS, ENHANCEDSTATUSCODES, 8BITMIME, DSN
```

📌 **SMTP Version Detected:** `Postfix smtpd`

---

## 🧪 Q2: Enumerate SMTP for Valid Usernames

To determine if the server exposes valid system usernames, we use the `smtp-user-enum` tool with the `VRFY` method.

> First attempt using default timeout didn’t return results, so we increased the wait time with `-w 15`.

```bash
smtp-user-enum -M VRFY -U /media/psf/Home/Downloads/footprinting-wordlist.txt -t 10.x.86.x -w 15
```

### ✅ Result:

```
10.129.86.244: rxxxx exists
```

---

## 🧾 Summary

| Check | Result |
|------|--------|
| SMTP Port Open | ✅ Port 25 open |
| SMTP Banner | `Postfix smtpd` |
| Valid User Found | `xxxx` |

---

## 🛡️ Why This Matters

The `VRFY` command on SMTP can be used by attackers to **brute-force usernames**. If a server responds with valid usernames, this can aid in:

- **Credential stuffing**
- **Phishing attacks**
- **Privilege escalation in later stages**

💡 **Recommendation:** Disable or restrict the `VRFY` command unless absolutely necessary.
