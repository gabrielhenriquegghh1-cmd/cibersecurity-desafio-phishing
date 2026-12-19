# 🎣 Building a Phishing Page with Kali Linux and SEToolkit

🌐 **[English](./README.md) | [Português](./README.pt.md)**

> Project Challenge — **Cybersecurity Program (DIO)**
> **Educational** demonstration of a phishing attack using the *Social-Engineer Toolkit* (SET) to clone a login page and harvest credentials in a **controlled lab environment**.

---

## ⚠️ Legal and Ethical Notice (read this first)

This project was developed **strictly for educational purposes**, as part of a cybersecurity bootcamp.

- ✅ All tests were performed in an **isolated lab**, using **my own test accounts and machines**.
- ❌ **Never** run this kind of attack against real websites (Facebook, banks, etc.) or against people without **formal, written authorization**.
- 📜 Harvesting other people's credentials without consent is a **crime** in Brazil (Law No. 12,737/2012 — the "Carolina Dieckmann Law" — and the General Data Protection Law, LGPD) and in most countries.

The goal here is to **understand how the attack works in order to defend against it**. Offensive security is only ethical when it is authorized.

---

## 🎯 Project Goal

Use **SEToolkit** to:

1. Clone a login page in a lab environment;
2. Host that fake page on a local server;
3. Understand how credentials typed by the "victim" (a test account) would be captured;
4. **Document the technical reasoning** and, most importantly, the **defenses** against this type of attack.

> **Note on the target page:** the original challenge proposes cloning Facebook. In practice, Facebook actively blocks direct cloning (see [Technical Decision](#-technical-decision--troubleshooting)), so this demonstration uses SET's built-in **Google** template via the *Credential Harvester*. The technique and the lessons are exactly the same.

---

## 🧠 What is Phishing and Social Engineering?

**Phishing** is a **social engineering** technique in which the attacker impersonates a trusted entity (a website, a company, a coworker) to trick the victim into handing over sensitive information — passwords, banking data, authentication codes.

Page cloning is one of the most common forms:

```
┌──────────────┐        ┌─────────────────────┐        ┌───────────────┐
│    Victim    │ ─────▶ │   FAKE cloned page   │ ─────▶ │   Attacker    │
│ (types password)│     │ (identical to real)  │        │ (captures data)│
└──────────────┘        └─────────────────────┘        └───────────────┘
        │                                                        │
        └──────────── redirected to the real site ──────────────┘
                         (to avoid raising suspicion)
```

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| **Kali Linux** | Linux distribution focused on security testing |
| **SEToolkit (SET)** | Social engineering framework (site cloning, phishing, etc.) |
| **Apache / SET's built-in web server** | Hosting the cloned page |
| **Browser (test machine)** | Simulates the "victim" access |

---

## 🧪 Lab Environment Setup

> The entire demonstration was done on an isolated local network, between test virtual machines.

```bash
# Update the system
sudo apt update && sudo apt upgrade -y

# Install SEToolkit (ships with Kali, but this ensures the latest version)
sudo apt install set -y

# Find the local IP of the attacker machine (for the cloned page)
ip addr show
```

---

## 📋 Step-by-Step Demonstration

### 1. Launch SEToolkit

```bash
sudo setoolkit
```

Accept the terms of use (they reinforce the **authorized** use of the tool).

### 2. Navigate the menus

SET works through numbered menus. The path used in this demonstration is:

| Step | Selected option |
|------|-----------------|
| 1 | `1) Social-Engineering Attacks` |
| 2 | `2) Website Attack Vectors` |
| 3 | `3) Credential Harvester Attack Method` |
| 4 | `1) Web Templates` *(built-in page — more reliable than cloning)* |

> ⚠️ **Common mistake:** do **not** pick `2) Metasploit Browser Exploit Method` in step 3 — that delivers malware, not a phishing page. For credential capture you need **`3) Credential Harvester Attack Method`**.

### 3. Configure the target

- **IP address for the POST back:** the local IP of the Kali (attacker) machine — the address that will receive the submitted data. Find it with `ip -4 addr show`.
- **Template:** choose `2) Google` from the list of built-in templates.

SET serves the fake Google page locally on port 80 and waits for input.

### 4. Simulate the "victim" access

On the **test machine** (or the same machine), browse to the Kali machine's IP. The fake login page looks virtually identical to the real one.

When a **test** username and password are typed and submitted, SET logs the data in the terminal and redirects the browser to the real site.

### 5. Observe the capture

In the SET terminal, the typed credentials appear in real time:

```
[*] WE GOT A HIT! Printing the output:
POSSIBLE USERNAME FIELD FOUND: Email=███████████████
POSSIBLE PASSWORD FIELD FOUND: Passwd=███████████████
[*] WHEN YOU'RE FINISHED, HIT CONTROL-C TO GENERATE A REPORT.
```

> ⚠️ In the lab, **only test / fictitious credentials should be used**. Never type real credentials into the fake page — they are stored in plaintext by SET. In the screenshots, all sensitive data (emails, passwords, IPs, session tokens) has been **redacted**.

---

## 🧩 Technical Decision & Troubleshooting

**Why not clone Facebook directly?**

When attempting `2) Site Cloner` with `https://facebook.com` (and even `https://mbasic.facebook.com`), SET returns:

```
[*] Error. Unable to clone this specific site. Check your internet connection.
```

The message is misleading — the internet connection was fine (`ping` and `curl -I https://www.facebook.com` both succeeded with `HTTP/2 200`). The real cause is that Facebook ships **anti-cloning protections** in its HTTP response headers:

- `x-frame-options: DENY`
- `content-security-policy: ...` (restricts where the page can be embedded/loaded)
- `cross-origin-resource-policy: same-origin`

These make SET's cloner fail. **Decision:** use SET's built-in **Web Template** for **Google** instead. It is served locally, does not depend on cloning a protected site, and demonstrates the exact same *Credential Harvester* technique — which is what the challenge is really about.

> Note: this SET version's Web Templates only include *Java Required*, *Google* and *Twitter* (no Facebook template), which is why Google was chosen.

---

## 📸 Screenshots

The process images are organized in the [`/images`](./images) folder (all sensitive data already redacted).

| Step | File |
|------|------|
| SET main menu | `images/2.png` |
| Website Attack Vectors | `images/3.png` |
| Web attack methods | `images/4.png` |
| Credential Harvester → Web Templates | `images/5.png` |
| IP for the POST back | `images/6.png` |
| Cloning / template started | `images/7.png` |
| **Captured credentials ("WE GOT A HIT!")** | `images/8.png` |
| Fake page as seen by the "victim" | `images/9.png` |

> **Blur/redact** any real sensitive data before publishing. In these images, emails, passwords, IPs and session tokens have already been blacked out.

---

## 🛡️ How to Defend Against This Attack (the most important part)

Understanding the attack helps you know **how to protect yourself**:

- **Always check the URL** in the address bar. Fake pages often use strange domains or IPs (e.g., `192.168.0.10` instead of `facebook.com`).
- **Don't trust the padlock / HTTPS alone**: a fake site can have HTTPS too, so the padlock by itself is not safety — check the **full domain**.
- **Enable two-factor authentication (2FA/MFA)**: even if the password leaks, the attacker can't get in without the second factor.
- **Don't click links in suspicious emails/messages**: type the site address manually.
- **Use a password manager**: it won't auto-fill your password on a fake domain, which serves as a warning.
- **Keep your browser and antivirus updated**: many anti-phishing filters block known pages.
- **Training and awareness**: most attacks exploit the human factor, not technology.

---

## 🎓 Key Takeaways

By completing this challenge, I was able to:

- Understand in practice how a **site cloning / credential harvesting** attack works;
- See how **simple and convincing** a social engineering attack can be;
- Learn why big sites (like Facebook) **resist cloning** through `X-Frame-Options` / CSP headers, and how to read those headers;
- Reinforce the importance of **defenses** (2FA, URL verification, awareness);
- Practice **technical documentation** and the use of **Git/GitHub** for version control.

---

## 📚 References

- [SEToolkit documentation (TrustedSec)](https://github.com/trustedsec/social-engineer-toolkit)
- [Kali Linux — SET](https://www.kali.org/tools/set/)
- Brazilian Law No. 12,737/2012 (cybercrimes) and Law No. 13,709/2018 (LGPD)
- Course material — Cybersecurity Program (DIO)

---

<div align="center">

**Project developed for educational purposes — Cybersecurity Program / DIO** 🛡️

</div>
