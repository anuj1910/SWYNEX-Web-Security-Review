
# SWYNEX Web Security Review (Task 3)

**Intern:** Anuj Agrawal  
**Intern ID:** SWX-APP-2026-9605F  
**Domain:** Cloud & Emerging Technology (Cyber Security)  
**Target Environment:** Authorized Local Lab — OWASP Juice Shop (`http://localhost:3000` via Docker on Kali Linux)  
**Date:** December 2026  

---

## 1. Executive Summary

This repository documents a defensive Web Security Review conducted against an authorized, locally hosted instance of **OWASP Juice Shop** (`http://localhost:3000`). The review evaluated authentication security, directory access controls, HTTP security headers, and API error handling. Critical and high-severity issues identified include SQL Injection authentication bypass on the login form, public directory listing exposing sensitive backup and internal files (`/ftp/`), and permissive CORS/missing security headers.

## 2. Scope & Methodology

* **Target Application:** OWASP Juice Shop (Local Docker Container on `http://localhost:3000`)
* **Tools Used:** `curl`, Firefox Developer Tools, manual OWASP Top 10 defensive checks
* **Methodology:** HTTP header inspection, forced browsing / directory access review, API input/error-handling verification, and authentication input validation testing.

---

## 3. Security Findings Summary

| ID | Affected Component | Severity | Summary of Finding |
| :--- | :--- | :--- | :--- |
| **W-01** | Login Endpoint (`/#/login`) | **Critical** | SQL Injection allows full Administrator authentication bypass (`' OR 1=1--`) |
| **W-02** | Public Directory (`/ftp/`) | **High** | Directory listing enabled, exposing internal documents, `.bak` files, and `.kdbx` database |
| **W-03** | HTTP Response Headers (`/`) | **Medium** | Overly permissive CORS (`Access-Control-Allow-Origin: *`) and missing CSP/HSTS headers |
| **W-04** | Product Search API (`/rest/products/search`) | **Informational** | Single-quote probe handled gracefully (`status: "success", data: []`) without stack trace leak |

---

## 4. Detailed Findings, Evidence & Remediation Recommendations

### Finding 01: SQL Injection Authentication Bypass (OWASP A03: Injection)

* **Affected Component:** User Login Form (`http://localhost:3000/#/login`)
* **Severity:** **Critical** — Unsanitized user input in the email field is concatenated directly into a backend SQL query. Submitting `' OR 1=1--` with an arbitrary password (`test123`) bypassed authentication and granted full administrative access to the application.
* **Evidence:**
  ![SQL Injection Login Bypass](evidence/04_sqli_login.png)
* **Recommended Remediation:**
  1. Replace raw SQL string concatenation with **parameterized queries (prepared statements)** or an ORM's safe query bindings.
  2. Enforce strict server-side input validation on email formats before querying the database.
  3. Implement multi-factor authentication (MFA) and account lockout policies for administrative accounts.

---

### Finding 02: Sensitive Data Exposure via Open Directory Listing (OWASP A01: Broken Access Control)

* **Affected Component:** Public FTP Directory (`http://localhost:3000/ftp/`)
* **Severity:** **High** — Directory indexing is enabled on `/ftp/`, exposing internal and sensitive files including `acquisitions.md`, `incident-support.kdbx` (KeePass database), `package.json.bak`, `package-lock.json.bak`, `coupons_2013.md.bak`, and `suspicious_errors.yml`.
* **Evidence:**
  ![Exposed FTP Directory](evidence/02_ftp_exposure.png)
* **Recommended Remediation:**
  1. Disable directory listing/indexing in the web server and application middleware configuration.
  2. Remove backup files (`.bak`), credential vaults (`.kdbx`), and internal documents from web-accessible directories.
  3. Enforce role-based access controls (RBAC) for any legitimate file download endpoints.

---

### Finding 03: Permissive CORS & Missing HTTP Security Headers (OWASP A05: Security Misconfiguration)

* **Affected Component:** Root HTTP Response Headers (`http://localhost:3000`)
* **Severity:** **Medium** — Header inspection revealed `Access-Control-Allow-Origin: *` (allowing any external origin to issue cross-origin requests) and the absence of `Content-Security-Policy` (CSP) and `Strict-Transport-Security` (HSTS) headers.
* **Evidence:**
  * Log file: `evidence/01_headers.txt`

  ```text
  HTTP/1.1 200 OK
  Access-Control-Allow-Origin: *
  X-Content-Type-Options: nosniff
  X-Frame-Options: SAMEORIGIN
  Permissions-Policy: payment=(self)
  ```

* **Recommended Remediation:**
  1. Restrict Access-Control-Allow-Origin to an explicit allowlist of trusted domains instead of `*`.
  2. Implement a strict Content-Security-Policy (CSP) header to mitigate Cross-Site Scripting (XSS) and unauthorized script execution.
  3. Serve the application over HTTPS and enable Strict-Transport-Security (HSTS).

---

### Finding 04: API Input & Error-Handling Verification

* **Affected Component:** Product Search Endpoint (`http://localhost:3000/rest/products/search?q='`)
* **Severity:** **Informational (Baseline Check)** — Sending a single-quote (`'`) probe returned a structured JSON response (`{"status": "success", "data": []}`) without exposing raw SQLite error messages or server stack traces.
* **Evidence:**
  ![API Input and Error Handling Verification](evidence/03_sqli_error.png)
* **Recommended Remediation:**
  1. Continue enforcing centralized, generic error handling across all REST endpoints so internal database errors are logged server-side and never returned to clients.

---

### 5. Authorization Disclaimer

All security testing documented in this repository was conducted strictly against a self-hosted, intentionally vulnerable local Docker instance of OWASP Juice Shop (`localhost:3000`). No third-party or external systems were targeted.
