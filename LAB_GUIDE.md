# Safe Lab Setup & Test Plan (1-Hour Sprint)

> **Only test systems you own or have explicit permission to test.**

## Targets (choose one)
- **OWASP Juice Shop** — Docker: `docker run --rm -p 3000:3000 bkimminich/juice-shop`
- **DVWA** — Docker: `docker run --rm -it -p 80:80 vulnerables/web-dvwa` (set security to Low)

## Tools
- Burp Suite / OWASP ZAP (proxy, crawl, active scan)
- sqlmap (SQL injection testing)

## 60-Minute Flow
- **0–5**: Recon & scope confirmation
- **5–15**: Mapping via proxy crawl
- **15–30**: SQLi & XSS payloads
- **30–45**: Auth/AuthZ checks (rate limiting, session rotation)
- **45–55**: Automated scan (ZAP/Burp)
- **55–60**: Reporting & screenshots

## Example Payloads
- SQLi: `admin' OR '1'='1`, `admin'--`
- XSS: `<script>alert(1)</script>`, `"><img src=x onerror=alert(1)>`
