<a href="https://waris206.github.io/Portfolio/">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
    <img src="assets/header-dark.svg" width="100%" alt="Muhammad Akash Waris, network and Zero Trust security engineer, co-founder of VulnFox">
  </picture>
</a>

<p align="center">
  <a href="https://waris206.github.io/Portfolio/"><img src="https://img.shields.io/badge/Portfolio-waris206.github.io-4fe0b6?style=for-the-badge&labelColor=0a0d11" alt="Portfolio"/></a>
  <a href="https://www.upwork.com/freelancers/~013695d0869d0cc8f7"><img src="https://img.shields.io/badge/Hire_me-Upwork-14a800?style=for-the-badge&logo=upwork&logoColor=white&labelColor=0a0d11" alt="Upwork"/></a>
  <a href="https://www.linkedin.com/in/muhammad-akash-waris-cyber"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0a0d11" alt="LinkedIn"/></a>
  <a href="https://tryhackme.com/p/XORgeist"><img src="https://img.shields.io/badge/TryHackMe-Top_1%25-C11111?style=for-the-badge&logo=tryhackme&logoColor=white&labelColor=0a0d11" alt="TryHackMe top 1%"/></a>
</p>

I harden Linux servers, fix Nginx and SSL, build WireGuard and IPsec VPNs, segment networks with pfSense and MikroTik, and design Zero Trust access. Final year BS Cyber Security at FAST NUCES Islamabad, Zero Trust Security Intern at [Protect Lab](https://waris206.github.io/Portfolio/#experience), and co-founder of [VulnFox](https://vulnfox.com/) (since March 2026).

## How my research decides who gets in

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/trust-flow-light.svg">
  <img src="assets/trust-flow-dark.svg" width="100%" alt="TwinGuard flow: client agent, payload blind relay, connector that checks every frame, trust engine fed by the digital twin, decision ALLOW, STEP-UP or REVOKE">
</picture>

[Certus TwinGuard](https://github.com/waris206/Certus_twinguard) is my final year project: Zero Trust for smart homes, where the home's physical state is part of every access decision. I'm co-author and lead architect, and our manuscript is submitted to *Computer Networks*. You can [try a simplified version of the decision rule](https://waris206.github.io/Portfolio/#playground) on my portfolio.

## Selected work

<details open>
<summary><b>Certus TwinGuard</b> · Zero Trust for digital-twin smart homes · Rust, Python, QUIC, ProVerif</summary>
<br>

| Result | What it measured |
|---|---|
| **0 / 65** | attack unlocks executed when the smart lock waited for the trust engine |
| **16 / 16** | ProVerif queries proven true for the protocol model |
| **42 / 51** | attacks flagged on the public UNSW IoT traces (AUC 0.800) |
| **221** | automated tests across engine, gateway, client, twin and 3D model |

[Repository](https://github.com/waris206/Certus_twinguard) · [Case study](https://waris206.github.io/Portfolio/projects/twinguard/)
</details>

<details>
<summary><b>ThreatLens</b> · VulnFox's first product, in private preview · malware and phishing triage</summary>
<br>

A fixed 0 to 100 risk score from PE imports, Authenticode signatures, entropy, YARA-Lite rules and hash reputation (VirusTotal, YARAify, MalwareBazaar). AI agents explain the score but can't change it. Also triages phishing emails from `.eml` files. The public repo holds v3.0.

[Repository](https://github.com/waris206/ThreatLens) · [Case study](https://waris206.github.io/Portfolio/projects/threatlens/)
</details>

<details>
<summary><b>Zero Trust WireGuard VPN Control Plane</b> · FastAPI, PostgreSQL, Redis · team project</summary>
<br>

Provisions WireGuard peers through an API instead of hand-edited configs: TOTP MFA, 15 minute JWTs, lockout after 5 failed logins, three roles, automatic IP management and a tamper-evident audit log chained with HMAC-SHA256.

[Repository](https://github.com/habib-here/Automated-Zero-Trust-WireGuard-VPN-Control-Plane) · [Case study](https://waris206.github.io/Portfolio/projects/zero-trust-vpn/)
</details>

<details>
<summary><b>HearthGuard</b> · MCP server for smart home investigations · Amazon Developer Hackathon 2026</summary>
<br>

Four MCP tools rebuild the event timeline, run transparent rules, compare compact indicators with other homes, and propose a response only after a human confirms. 48 tests, including a live MCP client over HTTP.

[Repository](https://github.com/waris206/HearthGuard) · [Case study](https://waris206.github.io/Portfolio/projects/hearthguard/)
</details>

<details>
<summary><b>Defense in Depth Network</b> · pfSense, VLANs, Nginx WAF, ClamAV, Zeek and ELK in GNS3</summary>
<br>

Four zones (LAN, Admin, DMZ, VPN) behind a default-deny pfSense perimeter, a WAF in front of the DMZ, an antivirus gateway for uploads, and mirrored traffic into Zeek and Kibana dashboards.

[Repository](https://github.com/waris206/Defense-in-Depth-Network-Security-Architecture) · [Case study](https://waris206.github.io/Portfolio/projects/defense-in-depth/)
</details>

<details>
<summary><b>Tools I maintain</b> · audits, email security, LLM testing, labs</summary>
<br>

| Tool | What it does |
|---|---|
| [NetGuard Audit Toolkit](https://github.com/waris206/Netguard-audit-toolkit) | read-only Linux and VPS posture audit with Markdown and JSON reports |
| [WebTrust Security Snapshot](https://github.com/waris206/WebTrust-Security-Snapshot) | grades a domain's DNS, TLS, email authentication and headers |
| [Email Security Analyzer](https://github.com/waris206/Email-Security-Analyzer) | SPF, DKIM, DMARC and blocklist checks from a raw `.eml` |
| [PromptShield](https://github.com/waris206/PromptShield) | authorised testing of LLM apps for prompt injection and leakage |
| [Applied Network Security](https://github.com/waris206/Applied-Network-Security) | reproducible labs, starting with a segmented Docker cyber range |
| [Binary Beasts CTF writeups](https://github.com/waris206/Binary_Beasts-CTF-Writeups) | writeups from the CTF team I lead |
</details>

## Toolkit

<p>
  <img src="https://skillicons.dev/icons?i=linux,ubuntu,debian,nginx,docker,cloudflare,aws,py,bash,rust,cpp,js,ts,fastapi,postgres,redis,git&perline=17" alt="Linux, Ubuntu, Debian, Nginx, Docker, Cloudflare, AWS, Python, Bash, Rust, C++, JavaScript, TypeScript, FastAPI, PostgreSQL, Redis, Git"/>
</p>

| Area | Tools |
|---|---|
| Networks and VPN | pfSense, OPNsense, MikroTik, WireGuard, IPsec, OpenVPN, VLANs |
| Servers | Ubuntu, Debian, Nginx, Docker, SSH, UFW, Fail2Ban, auditd |
| Detection and forensics | Zeek, Suricata, ELK, Wireshark, Autopsy, Volatility |
| Testing and analysis | Nmap, Burp Suite, HTTP Toolkit |

## Certifications

Google Cybersecurity Professional Certificate · Cisco Ethical Hacker · TryHackMe Junior Penetration Tester · TryHackMe SOC Level 1 · LetsDefend SOC Analyst · AWS Academy AWS Essentials

TryHackMe top 1% globally · Dean's List in 5 of 6 semesters

---

<sub>Lab and course builds are personal or team projects, not client work. All security testing is done only with explicit authorisation.</sub>
