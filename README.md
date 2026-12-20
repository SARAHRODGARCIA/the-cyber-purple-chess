<div align="center">

# ♞ The Cyber Purple Chess

**Interactive Multi-Agent Purple Teaming Simulation & Sandbox**

*Red Team vs. Blue Team colliding in a chess-inspired cybersecurity arena targeting **The Purple Bank (`$CHKM`)***

![Status](https://img.shields.io/badge/Status-In%20Development-a855f7?style=for-the-badge)
![Environment](https://img.shields.io/badge/Environment-Educational%20Sandbox-18181b?style=for-the-badge)
![Deployment](https://img.shields.io/badge/Hosted%20on-GitHub%20Pages-09090b?style=for-the-badge&logo=github)
![Focus](https://img.shields.io/badge/Focus-Purple%20Teaming%20%7C%20AI%20%7C%20Data%20Science-6d28d9?style=for-the-badge)

</div>

---

## 🎯 Overview

**The Cyber Purple Chess** is an interactive, educational **Purple Teaming** simulator built around a simulated in-memory banking API — **The Purple Bank (`$CHKM` - Checkmate Token)**.

The project unites **Cybersecurity & Ethical Hacking**, **Agentic AI Automation**, and **Data Science** in a visual chess-inspired dashboard. Players choose a side (**Red Team** or **Blue Team**), while the opposing team responds autonomously by exploiting vulnerabilities, analyzing behavioral logs, and enforcing dynamic firewall rules.

> **⚠️ Disclaimer:** This is a 100% controlled educational sandbox running in memory. There is **no real blockchain**, **no real cryptocurrencies**, and **no real financial assets** involved. All attack vectors are simulated strictly against the internal fictional ledger.

---

## ⚔️ Core Features

- **Dual-Role Gameplay:** Choose to enter as **Red Team (Pentest)** to exploit API flaws or as **Blue Team (SOC Analyst)** to monitor logs and defend the vault.
- **Autonomous Opponent Logic:** When playing as Red Team, the autonomous Blue Team detects anomalies and activates WAF rules automatically. When playing as Blue Team, the autonomous Red Team launches attacks from an anonymous wallet address (`0x7A9...4C2`).
- **Defense in Depth Architecture:** Simulates real-world transaction inspection flow (`Client → WAF / Firewall → Purple Bank API → Ledger Validation → Balance Update`).
- **Behavioral Log Analysis:** Real-time ledger tracking timestamps, endpoints, caller hashes, amounts, transaction status (`NORMAL`, `EXPLOIT OK`, `BLOCKED BY WAF`), and MITRE ATT&CK tags.

---

## 🛡️ Target Architecture & Vulnerabilities (MITRE ATT&CK)

The simulated **Purple Bank** exposes three public API endpoints containing intentional business-logic flaws mapped to the **MITRE ATT&CK** framework:

| Endpoint | Vulnerability | MITRE ID | Defensive WAF Rule (`active_rules`) |
| :--- | :--- | :---: | :--- |
| `POST /api/v1/vault/withdraw` | **Negative Amount Logic Flaw** (`amount <= 0` reverses subtraction and drains the vault) | `T1190` | `block_negative_amount` |
| `POST /api/v1/vault/batch-transfer` | **Missing Rate-Limit / Race Condition** (processes burst requests without throttling) | `T1499` | `rate_limit_strict` |
| `POST /api/v1/vault/transfer` | **Broken Access Control / IDOR** (transfers tokens from `0xAL1...088` without ownership check) | `T1078` | `enforce_ownership` |

### Simulated Wallets (`$CHKM`)
- **`0xCOF...001`** — Central Vault (Primary liquidity reserve: `100,000 $CHKM`)
- **`0xAL1...088`** — User Alice (Legitimate account / IDOR target: `5,000 $CHKM`)
- **`0x7A9...4C2`** — Unknown Origin (Anonymous wallet under behavioral monitoring: `100 $CHKM`)

---

## 🗺️ Project Roadmap & Stages

The platform is designed to scale across **7 integrated screens** plus a dedicated **Self-Audit & AppSec** phase:

- [x] **0. Splash Page (`index.html`)** — Role selection duel (*Red Team vs. Blue Team*) with dark-mode split glow
- [x] **2. The Purple Bank (`blockchain_api.html`)** — Light-mode glassmorphism fintech simulator, holographic wallets (`$CHKM`), WAF controls, and live ledger logs
- [ ] **1. The Chess Arena** — Dark-mode turn-based visual board with KPIs and agent reasoning cards (`Plan → Act → Observation`)
- [ ] **3. Red Team Kali Workbench** — Guided exploitation lab with **MITRE ATT&CK** playbooks
- [ ] **4. Blue Team SOC** — Incident response console aligned with **NIST SP 800-61**
- [ ] **5. Official Reports** — Technical Pentest Report (**PTES 7 Phases** + Legal/Compliance) & Executive Incident Report (**NIST**)
- [ ] **6. Data Science & Analytics** — Telemetry metrics (MTTD, MTTR, block rate) & CSV export (`simulacao_xadrez.csv`)
- [ ] **Plus — Self-Audit & AppSec (Purple Team on Itself)** — Proactive vulnerability hunting across the repository's own source code:
  - *Client-Side Inspection:* Auditing HTML/JS for DOM XSS, exposed logic, or bypassed WAF states
  - *Backend & AI Readiness:* Checking prompt injection risks, API key protection (BYOK/proxy), and input validation before integrating live LLMs
  - *Patching & Hardening:* Documenting findings and fixes as a real-world DevSecOps case study

---

## 📂 Repository Structure

```text
the-cyber-purple-chess/
├── index.html              # Splash Page (Choose your Team: Red vs. Blue)
├── blockchain_api.html     # Screen 2: The Purple Bank API & Live Simulator
├── assets/
│   └── splash.jpg          # Splash screen artwork
├── css/                    # (Planned) Shared modular stylesheets
└── js/                     # (Planned) Shared vault engine & AI agent logic
