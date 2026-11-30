# 🛡️ Phishing URL & Link Inspector

A client-side **Cybersecurity** web tool built with **HTML5**, **CSS3**, and **Vanilla JavaScript** that inspects suspicious URLs for common phishing red flags before clicking.

🔗 **Live Demo:** [Launch URL Inspector](https://mannusahu9571-v.github.io/phishing-url-inspector/)

---

## ✨ Security Checks Performed
- **Protocol Verification:** Flags unencrypted `http://` links lacking SSL/TLS.
- **IP Address Detection:** Detects raw IPv4 host addresses used to bypass domain reputation filters.
- **URL Obfuscation (`@` Symbol):** Identifies `@` tricks used to mask the actual destination host.
- **Subdomain & TLD Analysis:** Flags excessive subdomains and high-risk free TLDs (`.xyz`, `.tk`, `.ml`, `.top`, etc.).
- **Social Engineering Keywords:** Detects high-urgency lure terms (`login`, `verify`, `kyc`, `bank`, `update`) combined with structural anomalies.
- **One-Click Test Samples:** Built-in safe and phishing sample links for instant testing.

## 🛠️ Tech Stack
- **HTML5 & CSS3:** Dark-mode security dashboard UI with dynamic risk badges (`Low`, `Medium`, `High`).
- **JavaScript (ES6):** Native `URL()` API parsing, RegEx heuristic rules, and real-time risk scoring (`0–10`).

---
Developed by **Mannu Sahu (Meenakshi Teli)**
