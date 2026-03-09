# 🧪 API Security Testing Lab

A deliberately vulnerable **API security practice lab** built with Node.js and Express.
This project is designed to help security researchers, penetration testers, and bug bounty hunters practice common **API security vulnerabilities and attack techniques**.

The lab simulates insecure API implementations that can be exploited during testing.

---

# ⚠️ Disclaimer

This project contains **intentional security vulnerabilities** and should only be used for:

* Security training
* Bug bounty practice
* Educational purposes

Do **NOT deploy this application in production environments**.

---

# 🎯 Learning Objectives

This lab helps you practice:

* API authentication and authorization testing
* API version bypass
* Parameter pollution attacks
* Content-Type confusion
* IDOR vulnerabilities
* Data type confusion
* Header manipulation
* HTTP verb tampering
* API endpoint discovery

---

# 📦 Features

The lab contains intentionally vulnerable API endpoints such as:

* Multiple API versions (`/api/v1`, `/api/v3`)
* ID-based user endpoints
* Header-based authentication
* Wildcard endpoints
* Profile APIs vulnerable to parameter pollution
* Endpoints accepting multiple content types

---

# 🧰 Requirements

* Node.js
* npm
* Browser
* API testing tools such as:

Recommended tools:

* Burp Suite
* Postman
* curl

---

# ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/strylee/api-security-lab.git
cd api-security-lab
```

Install dependencies:

```bash
npm install express body-parser
```

---

# ▶️ Run the Lab

Start the server:

```bash
node app.js
```

You should see:

```
API Security Lab running on http://localhost:3002
```

Open in browser:

```
http://localhost:3002
```

---

# 🧪 Vulnerabilities Included

## API Version Bypass

Older API versions may lack security controls.

Example:

```
/api/v3/users/1
/api/v1/users/1
```

---

## HTTP Verb Tampering

Test different HTTP methods on the same endpoint.

Example:

```
GET /api/trips/1
POST /api/trips/1
DELETE /api/trips/1
```

---

## IDOR (Insecure Direct Object Reference)

Attempt to access other user records.

Example:

```
/api/v3/users/1
/api/v3/users/2
```

---

## HTTP Parameter Pollution

Multiple parameters may cause unexpected behavior.

Example:

```
/api/profile?user_id=admin&user_id=victim
```

---

## JSON Parameter Pollution

Duplicate JSON keys may override parameters.

Example:

```
{
"user_id":"admin",
"user_id":"victim"
}
```

---

## Header Manipulation

IDs passed in headers may allow access to other users.

Example header:

```
X-User-ID: 2
```

---

## Wildcard Endpoint Access

Some APIs accept wildcard routes.

Example:

```
/api/users/*
/api/users/% 
/api/users/.
```

---

## Content-Type Confusion

Test different content types for parsing inconsistencies.

Examples:

```
application/json
application/xml
application/x-www-form-urlencoded
```

---

## Data Type Confusion

Send unexpected data types to APIs.

Example payloads:

```
{"username":true}
{"username":null}
{"username":[true]}
{"username":{"$neq":"admin"}}
```

---

# 🔎 Example Endpoints

```
GET  /api/v3/users/:id
GET  /api/v1/users/:id
GET  /api/trips/:id
GET  /api/profile
POST /api/profile
GET  /api/header-user
POST /api/content
GET  /api/users/*
```

---

# 🧪 Recommended Testing Workflow

Typical API testing methodology:

1. Discover API endpoints
2. Test authentication and authorization
3. Check older API versions
4. Test HTTP verbs
5. Test parameter pollution
6. Manipulate headers
7. Try different content types
8. Send unexpected data types
9. Attempt ID enumeration

---

# 🛠 Useful Testing Tools

* Burp Suite
* Postman
* curl
* OWASP ZAP

---

# 📚 Additional Practice Labs

This project can be combined with other security labs such as:

* 2FA Bypass Lab
* Advanced Authentication Lab
* OAuth Security Testing Lab

---

# ⭐ Contributing

You can extend this lab by adding:

* GraphQL vulnerabilities
* JWT authentication flaws
* Rate limiting bypass
* Mass assignment attacks
* API key exposure scenarios

---

# 👨‍💻 Author

Created for **security training and bug bounty practice**.

---
