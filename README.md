# 🔐 Web Application Security – Internship Task

**Intern:** Oguntade Jeremiah Olayinka  
**Role:** Cybersecurity Intern @ Redynox  
**Date:** April 8, 2026  

---

## 📌 Overview

This project documents hands-on web application security testing performed on **OWASP Juice Shop** — a deliberately vulnerable web application used for security training. The task involved setting up the environment, scanning for vulnerabilities, and manually exploiting them.

---

## 🛠️ Tools & Technologies Used

| Tool | Purpose |
|------|---------|
| Docker | Container platform used to deploy Juice Shop |
| OWASP Juice Shop | Intentionally vulnerable target application |
| OWASP ZAP (Zed Attack Proxy) | Automated vulnerability scanner |
| Kali Linux | Penetration testing operating system |

---

## ⚙️ Setup & Installation

### 1. Deploy OWASP Juice Shop via Docker

```bash
# Install Docker
sudo apt update && sudo apt install -y docker-ce docker-ce-cli containerd.io

# Pull and run Juice Shop
docker run -d -p 4000:3000 bkimminich/juice-shop
```

Access the app at: `http://localhost:4000`

### 2. Install OWASP ZAP

```bash
sudo apt update
sudo apt install zaproxy -y
zaproxy
```

---

## 🔍 Vulnerabilities Discovered

### 1. 💉 SQL Injection (Authentication Bypass)

- **Severity:** High  
- **Discovery Method:** OWASP ZAP scan + manual testing  
- **Payload Used:** `bender@juice-sh.op' or' 1=1--`  
- **Impact:** Bypassed login authentication and gained unauthorized access to user account  

**Fix:**
- Use parameterized queries / prepared statements
- Validate and sanitize all user inputs
- Use ORM frameworks (Hibernate, Sequelize)
- Apply least privilege on database accounts

---

### 2. 🖥️ Cross-Site Scripting (XSS)

- **Severity:** Medium–High  
- **Discovery Method:** ZAP alert + manual DOM-XSS test  
- **Payload Used:** `<iframe src="javascript:alert('xss')">`  
- **Impact:** Malicious script execution in victim's browser; enables session hijacking, data theft, account takeover  

**Fix:**
- Sanitize and validate all user input
- Apply output encoding (escape `<`, `>`, `"`, `&`)
- Implement Content Security Policy (CSP) headers
- Use libraries like DOMPurify

---

### 3. 🚫 Cross-Site Request Forgery (CSRF)

- **Severity:** Medium  
- **Discovery Method:** ZAP detected missing Anti-CSRF tokens in HTML forms  
- **Impact:** Attackers can trick authenticated users into performing unintended actions  

**Fix:**
- Implement CSRF tokens (unique per form/session)
- Enable `SameSite=Strict` cookies
- Verify `Origin` and `Referer` headers
- Use POST for all state-changing requests

---

### 4. 🔒 Missing Content Security Policy (CSP) Header

- **Severity:** Medium  
- **Discovery Method:** ZAP passive scan  
- **Impact:** No restriction on what scripts/resources the browser can load, increasing XSS risk  

**Fix:**
- Configure web server to set the `Content-Security-Policy` response header

---

## 🛡️ Key Takeaways

- Never trust client-side input — always validate server-side
- Automated scanners like ZAP are a great first step, but manual testing reveals deeper issues
- Defense in depth: combining multiple mitigations is stronger than any single fix
- Security should be integrated from the design phase, not added as an afterthought

---

## 📂 Project Structure

```
├── README.md
└── WEB_APPLICATION_SECURITY.pdf   # Full task report with screenshots
```

---

## 📚 References

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- [OWASP ZAP](https://www.zaproxy.org/)
- [OWASP CSRFGuard](https://owasp.org/www-project-csrfguard/)
