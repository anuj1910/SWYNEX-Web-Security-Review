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


## Recommended Remediation

The following security improvements are recommended to strengthen the application's security posture:

1. **Restrict Cross-Origin Resource Sharing (CORS):** Configure the `Access-Control-Allow-Origin` header to allow only explicitly trusted domains instead of using the wildcard (`*`). This prevents unauthorized origins from accessing application resources.

2. **Implement Content Security Policy (CSP):** Configure a strict Content-Security-Policy (CSP) header to mitigate Cross-Site Scripting (XSS) attacks and prevent unauthorized script execution.

3. **Enforce HTTPS and HSTS:** Serve the application exclusively over HTTPS and enable HTTP Strict Transport Security (HSTS) to ensure secure communication and prevent protocol downgrade attacks.

---

## Finding 04: API Input & Error-Handling Verification

**Affected Component:** Product Search Endpoint  
**Endpoint:** `http://localhost:3000/rest/products/search?q='`  
**Severity:** Informational (Baseline Check)

### Description

The Product Search API endpoint was tested by submitting a single-quote (`'`) character as an input parameter to evaluate its input handling and error-management behavior.

The endpoint returned a structured JSON response without exposing raw database error messages, SQLite errors, or server-side stack traces.

### Evidence

**Request:**
```http
GET /rest/products/search?q=' HTTP/1.1
Host: localhost:3000
```

**Observed Response:**
```json
{
  "status": "success",
  "data": []
}
```

### Security Impact

The application handled the test input gracefully and returned a structured JSON response. No internal database error messages or server stack traces were exposed to the client during this baseline check.

This observation indicates appropriate error handling for the tested input. However, a single test does not establish that all API endpoints are protected against SQL injection or other input-related vulnerabilities.

### Recommended Remediation

1. Continue enforcing centralized and consistent error handling across all REST API endpoints.
2. Ensure internal database errors, exception details, and server stack traces are logged securely on the server side and never exposed to clients.
3. Return generic, structured error messages to clients without revealing sensitive implementation details.
4. Implement server-side input validation and parameterized SQL queries to reduce the risk of SQL injection.
5. Conduct periodic API security testing to verify consistent input validation and error-handling behavior across all endpoints.

---

## 5. Authorization Disclaimer

All security testing documented in this repository was conducted strictly against a self-hosted, intentionally vulnerable local Docker instance of OWASP Juice Shop running at:

`http://localhost:3000`

No third-party applications, external infrastructure, production environments, or systems belonging to other individuals or organizations were targeted.

All testing activities were performed within an authorized, isolated lab environment for educational purposes, security assessment practice, and vulnerability identification.

The findings and recommendations documented in this repository are intended to demonstrate security testing methodologies and promote secure application development practices.
