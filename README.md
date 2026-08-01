# Web Application Security Assessment — OWASP Juice Shop

**DAST engagement using OWASP ZAP, with manual verification of every automated finding.**

**Key skills demonstrated:** Black-box DAST · OWASP Top 10 testing · OWASP ZAP (spidering, active scanning, alert triage) · manual vulnerability verification · security header review · authentication/session testing · risk prioritization · compliance mapping (OWASP, PCI DSS v4.0, GDPR, CCPA)

---

## Executive Dashboard

| | |
|---|---|
| **Status** | Complete |
| **Assessment type** | Black-box DAST, single target |
| **Target** | OWASP Juice Shop (Node.js / Angular / SQLite) |
| **Environment** | Kali Linux VM → Docker (`localhost:3000`) |
| **Primary tool** | OWASP ZAP 2.17.0 (spider + active scanner) |
| **Methodology** | OWASP Testing Guide — recon, spider, active scan, manual verification, reporting |
| **Deliverables** | README case study, Security Assessment Report (PDF), architecture diagram, evidence screenshots |

---

## Quick facts

| Metric | Value |
|---|---|
| Endpoints observed | 5,202 |
| Alerts raised against target | 14 (of 29 total logged — 15 were incidental non-target traffic, filtered out) |
| Confirmed findings | 9 |
| High / Medium / Low / Info | 1 / 6 / 3 / 4 |

---

## Repository navigation

```
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   └── Security_Assessment_Report.pdf   # full write-up, all 9 findings
├── architecture/
│   └── lab_architecture.png             # assessment pipeline diagram
└── evidence/                            # numbered screenshots, referenced below
```

---

## Architecture

![Assessment architecture](architecture/lab_architecture.png)

Kali Linux VM → OWASP ZAP (proxy + scanner) → OWASP Juice Shop in Docker → manual verification → risk report. Vulnerabilities were identified purely through observed traffic — login endpoint (SQLi), response headers (missing CSP/anti-clickjacking/HSTS), and client-side storage (JWT in Local Storage). No source review was performed.

<img src="evidence/02_target_homepage.jpeg" width="800" alt="OWASP Juice Shop homepage confirming the target is deployed and reachable">

*Target confirmed live and reachable at `localhost:3000` before testing began.*

## Assessment workflow

1. **Reconnaissance** — deployed Juice Shop in Docker, confirmed core functionality.
2. **Spidering** — mapped endpoints with ZAP's spider.
3. **Active scanning** — ran ZAP's automated scan to generate alerts.
4. **Manual verification** — filtered incidental traffic, confirmed each alert against actual request/response behavior rather than accepting scanner output at face value.
5. **Reporting** — wrote up confirmed findings with business impact and remediation, mapped to OWASP Top 10 / PCI DSS v4.0 / GDPR / CCPA.

<img src="evidence/06_alerts_summary.jpeg" width="800" alt="ZAP alert summary showing both target and incidental non-target alerts">

*Raw alert list before filtering — non-target domains (Bing, Microsoft) sit alongside Juice Shop alerts, which is why every alert was checked against the target before being counted.*

## Findings summary

| ID | Finding | Risk | OWASP Top 10 |
|---|---|---|---|
| V-001 | SQL Injection — login endpoint, unauthenticated auth bypass | High | A03:2021 |
| V-002 | Missing Content-Security-Policy header | Medium | A05:2021 |
| V-003 | JWT stored in browser Local Storage | Medium | A02:2021 |
| V-004 | Missing anti-clickjacking header | Medium | A05:2021 |
| V-005 | Session cookies missing `HttpOnly` | Medium | A05:2021 |
| V-006 | Session cookies missing `Secure` | Medium | A05:2021 |
| V-007 | Session cookies missing `SameSite` | Medium | A05:2021 |
| V-008 | Verbose error messages | Low | A05:2021 |
| V-009 | Overly permissive CORS | Low | A05:2021 |

**Highest-impact finding (V-001):** the login form's `email` field reaches a backend SQL query unparameterized, allowing authentication bypass — including for the admin account. Full detail, and V-004–V-009, are in `docs/Security_Assessment_Report.pdf`.

<img src="evidence/09_sql_injection_alert_detail.jpeg" width="800" alt="ZAP alert detail pane showing the SQL Injection finding at High risk">

*V-001 as flagged by ZAP's active scanner — High risk, confirmed manually against the request/response pair.*

<img src="evidence/10_jwt_local_storage.jpeg" width="800" alt="Browser DevTools showing the JWT session token stored in Local Storage">

*V-003 — the session token is readable in DevTools → Application → Local Storage, exposing it to any script running on the page.*

## Business impact

If exploited on a production system handling real customer data, V-001 constitutes a direct path to unauthorized account access and a reportable personal-data breach under GDPR/CCPA. The header and cookie findings (V-002 through V-007) compound this by widening the blast radius of any client-side attack (e.g. XSS) and exposing session tokens to script-based theft.

## Evidence

`evidence/` (11 images, numbered in workflow order):

| # | File | Shows |
|---|---|---|
| 01 | `01_docker_deployment.jpeg` | Juice Shop container running in Docker |
| 02 | `02_target_homepage.jpeg` | Target reachable and functional |
| 03 | `03_zap_setup.jpeg` | ZAP session setup |
| 04 | `04_spider_running.jpeg` | Spidering in progress |
| 05 | `05_active_scan_running.jpeg` | Active scan in progress |
| 06 | `06_alerts_summary.jpeg` | Raw alert list — includes non-target (Bing/Microsoft) domains alongside Juice Shop alerts, the source of the noise-filtering step |
| 07 | `07_report_generation.jpeg` | Report scope/sites configuration |
| 08 | `08_zap_html_report.jpeg` | Generated ZAP HTML report |
| 09 | `09_sql_injection_alert_detail.jpeg` | V-001 — SQL Injection alert detail (High risk) |
| 10 | `10_jwt_local_storage.jpeg` | V-003 — JWT visible in DevTools → Local Storage |
| 11 | `11_html_report_sql_injection_section.jpeg` | V-001 as it appears in the final report, with OWASP/PCI/HIPAA tags |

## Documentation

- `docs/Security_Assessment_Report.pdf` — full findings write-up

<img src="evidence/11_html_report_sql_injection_section.jpeg" width="800" alt="OWASP ZAP report excerpt showing the SQL Injection finding with OWASP, PCI DSS, and HIPAA tags">

*V-001 as it appears in the generated ZAP report, tagged against OWASP 2021 A03, PCI DSS, and CWE-89.*

## Limitations

Black-box DAST against a single non-production lab target. No source code review or infrastructure testing. No real payment gateway — payment-flow and card-data handling were not tested. Single scan/verification pass — reflects methodology, not a certification of any production system.

## Disclaimer

This repository presents a sanitized public version of a web application security assessment. All client and organization identifiers have been removed while preserving the technical methodology, findings, and evidence.

## About the author

**Kshitij Randhire** — aspiring SOC Analyst / Security Analyst with a focus on practical web application security assessments. This project reflects hands-on DAST tooling practice, manual verification discipline, and translating technical findings into risk language.
