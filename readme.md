# SQLi Authentication Bypass Lab (Vulnerable vs Secure)

A hands-on local **PHP + MySQL** lab demonstrating how **SQL Injection (SQLi) authentication bypass** works due to unsafe query concatenation, and how to remediate it using **Parameterized Queries (Prepared Statements)**[cite: 1, 2].

> **Disclaimer:** Built strictly for educational and local testing purposes inside an isolated XAMPP environment. Never test SQL injection payloads against systems you do not own or have explicit permission to assess.

---

## Tech Stack
* **Environment:** XAMPP (Apache + MySQL)
* **Backend:** PHP 8+ (`mysqli`)
* **Database:** MySQL / phpMyAdmin (`test db`)
* **Frontend:** HTML5 / CSS3 (Dark-mode UI with live SQL query display for proof-of-concept)

---

## Project Structure
```text
my_lab/
├── login_vulnerable.php   # Intentionally vulnerable login page (direct string concatenation)
├── login_secure.php       # Hardened login page (Prepared Statements)
├── db_setup.sql           # SQL script to create the database and dummy user
├── screenshots/
│   ├── sqli_bypass.png    # Proof of successful SQLi login bypass
│   └── sqli_blocked.png   # Proof of SQLi blocked by prepared statements
├── .gitignore
└── README.md
