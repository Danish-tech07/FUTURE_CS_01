# Web Application Security Test Report (Sample)
**Target (Lab)**: OWASP Juice Shop / DVWA  
**Date**: 2025-08-20  
**Tools**: Burp Suite, OWASP ZAP, sqlmap

## Executive Summary
Time-boxed testing revealed typical high-risk issues (SQLi, XSS, weak auth).

## Findings Summary
| ID | Title | Severity | CWE | Endpoint | Parameter |
|----|-------|----------|-----|----------|-----------|
| F-01 | SQL Injection in Login | Critical | CWE-89 | /login | email,password |
| F-02 | SQL Injection in Search | High | CWE-89 | /search | q |
| F-03 | Stored XSS in Comments | High | CWE-79 | /comments | message |
| F-04 | Reflected XSS in Search | Medium | CWE-79 | /search | q |
| F-05 | Missing Rate Limiting on Login | Medium | CWE-307 | /login | email |
| F-06 | Session Not Rotated After Login | Medium | CWE-384 | /login | Cookie |
| F-07 | Insecure Cookies | Medium | CWE-614 | Site-wide | Cookie |
| F-08 | Missing CSP | Low | CWE-693 | Site-wide | N/A |
| F-09 | Verbose Errors | Low | CWE-209 | /product | id |
| F-10 | Sensitive Info in JS | Low | CWE-200 | /static/*.js | N/A |

## Detailed Example (F-01 SQL Injection in Login)
- **PoC**: `admin' OR '1'='1` in username.
- **Impact**: Auth bypass and potential data extraction via sqlmap.
- **Mitigation**: Parameterized queries, least-privileged DB user, generic errors.

## Evidence
Place screenshots and request/response logs in `evidence_placeholders/` and link them here.
