# Khalid-Abiola-Cyber-Portfolio-Readme


Perfect 👌 Khalid — let’s start with a **GitHub project template (README)** you can use to show your cybersecurity work professionally.
You can copy this into your GitHub repo as `README.md`.

---

## 🛡️ Cybersecurity Portfolio — Khalid Abiola

### 👋 About Me

I’m a passionate cybersecurity learner focused on network security, vulnerability assessment, and threat detection.
I enjoy exploring tools like **Nmap, Wireshark, Snort, and OpenVAS** to understand how attackers operate — and how to defend systems effectively.

---

### 🧰 Tools & Skills

* **Network Scanning:** Nmap, Netdiscover
* **Traffic Analysis:** Wireshark
* **Intrusion Detection:** Snort
* **Vulnerability Assessment:** OpenVAS
* **Operating Systems:** Kali Linux, Ubuntu, Windows
* **Scripting Basics:** Bash

---

### 📂 Projects

#### 🔍 1. Network Scanning Report (Nmap)

**Goal:** Identify open ports and services on a local host.
**Tools:** Nmap
**Command Used:**

```bash
nmap -sS -A -T4 -oN nmap_scan.txt <target-ip>
```

**Findings:**

* Detected 5 open ports (22, 80, 139, 445, 8080)
* Possible outdated Apache service
  **Remediation:** Update vulnerable services, enable firewall, and disable unused ports.

---

#### 🧪 2. Network Traffic Analysis (Wireshark)

**Goal:** Capture and analyze web traffic for insecure protocols.
**Tools:** Wireshark
**Filters Used:** `http`, `tcp.port == 80`
**Findings:** Detected plaintext HTTP traffic; user credentials visible.
**Remediation:** Enforce HTTPS with TLS encryption.

---

#### 🧰 3. Linux Hardening (Kali/Ubuntu)

**Goal:** Reduce attack surface by securing system configuration.
**Steps Taken:**

* Disabled SSH root login
* Configured UFW firewall
* Removed unnecessary services
* Enforced strong password policy

---

#### 🕵️‍♂️ 4. TryHackMe Labs & Badges

**Platform:** TryHackMe
**Path:** Complete Beginner

---

### 📈 Future Goals

* Earn **CompTIA Security+** or **eJPT** certification
* Learn more about **incident response and penetration testing**
* Contribute to open-source security projects

---

### 📫 Contact Me

* **LinkedIn:** [Your LinkedIn link here]
* **Email:** Khalidabiola80@gmail.com
