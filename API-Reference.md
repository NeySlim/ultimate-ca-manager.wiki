# 🔌 REST API Reference

Complete documentation for the Ultimate Certificate Manager v2.98 REST API.

---

## 📋 Table of Contents

1. [Introduction](#introduction)
2. [Authentication](#authentication)
3. [CA Endpoints](#ca-endpoints)
4. [Certificate Endpoints](#certificate-endpoints)
5. [Reports Endpoints](#reports-endpoints)
6. [SCEP Endpoints](#scep-endpoints)
7. [Error Codes](#error-codes)
8. [Examples](#examples)

---

## 🎯 Introduction

### Base URL

```
https://<your-server>:8443/api/v2
```

### Format

- **Request**: JSON
- **Response**: JSON
- **Encoding**: UTF-8

### Required Headers

```http
Content-Type: application/json
```

Authentication is handled via **session cookies** (set automatically on login) or **API keys** (`X-API-Key` header).

---

## 🔐 Authentication

UCM uses session-based authentication. On successful login, the server sets an HTTP-only session cookie that authenticates subsequent requests. For automation, API keys are also supported.

### Password Login

**Endpoint**: `POST /api/v2/auth/login/password`

**Request**:
```json
{
  "username": "admin",
  "password": "your_password"
}
```

**Response**:
```json
{
  "success": true,
  "data": {
    "user": {
      "id": 1,
      "username": "admin",
      "role": "admin"
    },
    "role": "admin",
    "permissions": ["*"],
    "csrf_token": "abc123..."
  }
}
```

### mTLS Login

**Endpoint**: `POST /api/v2/auth/login/mtls`

Authenticate using a client certificate presented during the TLS handshake.

### 2FA Completion

**Endpoint**: `POST /api/v2/auth/login/2fa`

Complete TOTP two-factor authentication after initial password login.

### Verify Session

**Endpoint**: `GET /api/v2/auth/verify`

Check if the current session is valid.

### Available Auth Methods

**Endpoint**: `GET /api/v2/auth/methods`

Detect which authentication methods are enabled on the server.

### Password Reset

**Request reset**: `POST /api/v2/auth/forgot-password`

**Complete reset**: `POST /api/v2/auth/reset-password`

### Logout

**Endpoint**: `POST /api/v2/auth/logout`

### Using Session Cookies

```bash
# Login and save session cookie to file
curl -sk -X POST https://localhost:8443/api/v2/auth/login/password \
     -H "Content-Type: application/json" \
     -c cookies.txt \
     -d '{"username":"admin","password":"your_password"}'

# Use the session cookie for subsequent requests
curl -sk -b cookies.txt \
     https://localhost:8443/api/v2/cas
```

### Using API Keys

For automation, create an API key in Account → API Keys and pass it as `X-API-Key: ucm_ak_...` header. No login or session management is required.

```bash
curl -sk https://localhost:8443/api/v2/cas \
     -H "X-API-Key: ucm_ak_your_api_key_here"
```

---

## 🏛️ CA Endpoints

### List CAs

**Endpoint**: `GET /api/v2/cas`

**Query Parameters**:
```
?status=active          # active, revoked, all
?type=root             # root, intermediate
?page=1
&limit=20
```

**Response**:
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "common_name": "My Root CA",
      "serial_number": "1A2B3C4D5E6F",
      "type": "root",
      "status": "active",
      "key_type": "RSA",
      "key_size": 4096,
      "not_before": "2026-01-01T00:00:00Z",
      "not_after": "2046-01-01T00:00:00Z",
      "issued_certs": 45,
      "created_at": "2026-01-01T00:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 3,
    "pages": 1
  }
}
```

### Get a CA

**Endpoint**: `GET /api/v2/cas/{id}`

**Response**:
```json
{
  "success": true,
  "data": {
    "id": 1,
    "common_name": "My Root CA",
    "organization": "Example Inc.",
    "country": "FR",
    "serial_number": "1A2B3C4D5E6F",
    "type": "root",
    "parent_ca_id": null,
    "status": "active",
    "key_type": "RSA",
    "key_size": 4096,
    "hash_algorithm": "SHA384",
    "not_before": "2026-01-01T00:00:00Z",
    "not_after": "2046-01-01T00:00:00Z",
    "subject_dn": "CN=My Root CA,O=Example Inc.,C=FR",
    "issuer_dn": "CN=My Root CA,O=Example Inc.,C=FR",
    "certificate_pem": "-----BEGIN CERTIFICATE-----\n...",
    "crl_url": "http://pki.example.com/crl/1.crl",
    "ocsp_url": "http://ocsp.example.com",
    "issued_certificates": 45,
    "revoked_certificates": 2,
    "created_at": "2026-01-01T00:00:00Z",
    "updated_at": "2026-01-01T00:00:00Z"
  }
}
```

### Create a CA

**Endpoint**: `POST /api/v2/cas`

**Request**:
```json
{
  "type": "intermediate",
  "parentCAId": 1,
  "commonName": "My Issuing CA",
  "organization": "Example Inc.",
  "organizationalUnit": "PKI Services",
  "country": "FR",
  "state": "Ile-de-France",
  "locality": "Paris",
  "keyAlgo": "RSA",
  "keySize": "4096",
  "validityYears": 10
}
```

**Response**:
```json
{
  "success": true,
  "message": "CA created successfully",
  "data": {
    "id": 2,
    "serial_number": "7F8E9D0C1B2A",
    "certificate_pem": "-----BEGIN CERTIFICATE-----\n..."
  }
}
```

### Export a CA

**Endpoint**: `GET /api/v2/cas/{id}/export`

**Query Parameters**:
```
?format=pem            # pem, der, pkcs12
&include_key=false     # true/false (admin only)
&include_chain=true    # true/false
&password=xxx          # required if include_key=true
```

**Response**:
```json
{
  "success": true,
  "data": {
    "format": "pem",
    "certificate": "-----BEGIN CERTIFICATE-----\n...",
    "chain": "-----BEGIN CERTIFICATE-----\n...",
    "filename": "my-issuing-ca.pem"
  }
}
```

### Revoke a CA

**Endpoint**: `POST /api/v2/cas/{id}/revoke`

**Request**:
```json
{
  "reason": "key_compromise"
}
```

**Reasons**:
- `unspecified`
- `key_compromise`
- `ca_compromise`
- `affiliation_changed`
- `superseded`
- `cessation_of_operation`

**Response**:
```json
{
  "success": true,
  "message": "CA revoked successfully"
}
```

---

## 📜 Certificate Endpoints

### List Certificates

**Endpoint**: `GET /api/v2/certificates`

**Query Parameters**:
```
?status=valid              # valid, revoked, expired, expiring
?ca_id=1                   # Filter by CA ID
&search=example.com        # CN, serial, subject, description
&page=1
&per_page=20               # default: 20, max: 100
&sort_by=subject           # subject, issuer, valid_to, valid_from, created_at, serial_number, key_algo, status
&sort_order=desc           # asc, desc
```

**Response**:
```json
{
  "success": true,
  "data": [
    {
      "id": 123,
      "refid": "a1b2c3d4-e5f6-...",
      "serial_number": "4F5E6D7C8B9A",
      "common_name": "www.example.com",
      "descr": "Production web server",
      "cert_type": "server",
      "status": "valid",
      "caref": "f7e8d9c0-b1a2-...",
      "issuer": "CN=My Issuing CA,O=Example Inc.,C=FR",
      "key_algo": "RSA",
      "not_before": "2026-01-01T00:00:00Z",
      "not_after": "2027-01-01T00:00:00Z",
      "days_remaining": 365,
      "san_dns": ["www.example.com", "example.com"],
      "san_ip": [],
      "san_email": [],
      "san_uri": [],
      "created_at": "2026-01-01T00:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "per_page": 20,
    "total": 150,
    "pages": 8
  }
}
```

### Get a Certificate

**Endpoint**: `GET /api/v2/certificates/{id}`

**Response**:
```json
{
  "success": true,
  "data": {
    "id": 123,
    "refid": "a1b2c3d4-e5f6-...",
    "serial_number": "4F5E6D7C8B9A",
    "common_name": "www.example.com",
    "descr": "Production web server",
    "organization": "Example Inc.",
    "cert_type": "server",
    "status": "valid",
    "caref": "f7e8d9c0-b1a2-...",
    "key_algo": "RSA",
    "key_type": "RSA",
    "key_size": 2048,
    "has_private_key": true,
    "signature_algorithm": "SHA256withRSA",
    "not_before": "2026-01-01T00:00:00Z",
    "not_after": "2027-01-01T00:00:00Z",
    "days_remaining": 365,
    "subject_dn": "CN=www.example.com,O=Example Inc.,C=FR",
    "issuer_dn": "CN=My Issuing CA,O=Example Inc.,C=FR",
    "san_dns": ["www.example.com", "example.com"],
    "san_ip": [],
    "san_email": [],
    "san_uri": [],
    "extensions": {
      "key_usage": ["digitalSignature", "keyEncipherment"],
      "extended_key_usage": ["serverAuth"]
    },
    "pem": "-----BEGIN CERTIFICATE-----\n...",
    "revoked_at": null,
    "revoke_reason": null,
    "created_at": "2026-01-01T00:00:00Z"
  }
}
```

### Issue a Certificate

**Endpoint**: `POST /api/v2/certificates`

**Request**:
```json
{
  "ca_id": 2,
  "cert_type": "server",
  "cn": "www.example.com",
  "organization": "Example Inc.",
  "organizational_unit": "IT",
  "country": "FR",
  "state": "Ile-de-France",
  "locality": "Paris",
  "san_dns": ["www.example.com", "example.com"],
  "san_ip": ["192.168.1.100"],
  "key_type": "RSA",
  "key_size": "2048",
  "validity_days": 365
}
```

**Response**:
```json
{
  "success": true,
  "message": "Certificate issued successfully",
  "data": {
    "id": 124,
    "serial_number": "9A8B7C6D5E4F",
    "certificate_pem": "-----BEGIN CERTIFICATE-----\n...",
    "private_key_pem": "-----BEGIN PRIVATE KEY-----\n..."
  }
}
```

### Sign a CSR

**Endpoint**: `POST /api/v2/csrs/{id}/sign`

**Request**:
```json
{
  "ca_id": 2,
  "cert_type": "server",
  "validity_days": 365
}
```

**Response**:
```json
{
  "success": true,
  "message": "CSR signed successfully",
  "data": {
    "id": 125,
    "serial_number": "3E4F5A6B7C8D",
    "certificate_pem": "-----BEGIN CERTIFICATE-----\n..."
  }
}
```

### Export a Certificate

**Endpoint**: `GET /api/v2/certificates/{id}/export`

**Query Parameters**:
```
?format=pkcs12         # pem, der, pkcs12
&include_chain=true    # true/false
&password=xxx          # required for pkcs12
```

### Renew a Certificate

**Endpoint**: `POST /api/v2/certificates/{id}/renew`

**Request**:
```json
{
  "validity_days": 365,
  "reuse_key": false
}
```

### Revoke a Certificate

**Endpoint**: `POST /api/v2/certificates/{id}/revoke`

**Request**:
```json
{
  "reason": "key_compromise"
}
```

---

## 📊 Reports Endpoints

### List Report Types

**Endpoint**: `GET /api/v2/reports/types`

Returns all available report types.

**Permission**: `read:audit`

**Response**:
```json
{
  "success": true,
  "data": [
    {
      "type": "expiring_certificates",
      "description": "Certificates expiring within specified days",
      "formats": ["csv", "json"]
    },
    {
      "type": "revoked_certificates",
      "description": "All revoked certificates with revocation details",
      "formats": ["csv", "json"]
    },
    {
      "type": "ca_hierarchy",
      "description": "CA structure and per-CA statistics",
      "formats": ["csv", "json"]
    },
    {
      "type": "audit_summary",
      "description": "Security events and user activity summary",
      "formats": ["csv", "json"]
    },
    {
      "type": "compliance_status",
      "description": "Policy compliance and violation summary",
      "formats": ["csv", "json"]
    },
    {
      "type": "certificate_inventory",
      "description": "Complete certificate list with status and metadata",
      "formats": ["csv", "json"]
    }
  ]
}
```

### Generate Report

**Endpoint**: `POST /api/v2/reports/generate`

**Permission**: `read:audit`, `export:audit`

**Request**:
```json
{
  "report_type": "expiring_certificates",
  "format": "csv"
}
```

### Download Report

**Endpoint**: `GET /api/v2/reports/download/{report_type}`

**Query Parameters**:
```
?format=csv            # csv, json
```

**Permission**: `read:audit`, `export:audit`

**Example**:
```bash
curl -sk -b cookies.txt \
  "https://localhost:8443/api/v2/reports/download/expiring_certificates?format=csv" \
  -o expiring-certs.csv
```

### Download Executive PDF

**Endpoint**: `GET /api/v2/reports/executive-pdf`

Returns a multi-section PDF report with cover page, executive summary, risk assessment, certificate inventory, compliance status, lifecycle analysis, CA infrastructure, and recommendations.

**Permission**: `read:audit`, `export:audit`

**Response**: Binary PDF (`Content-Type: application/pdf`, filename: `ucm-executive-report.pdf`)

**Example**:
```bash
curl -sk -b cookies.txt \
  https://localhost:8443/api/v2/reports/executive-pdf \
  -o ucm-executive-report.pdf
```

### Get Schedule Configuration

**Endpoint**: `GET /api/v2/reports/schedule`

**Permission**: `read:audit`

**Response**:
```json
{
  "success": true,
  "data": {
    "expiring_certificates": {
      "enabled": true,
      "frequency": "daily",
      "time": "07:00",
      "day_of_week": 1,
      "day_of_month": 1,
      "recipients": ["admin@example.com"],
      "format": "csv"
    },
    "revoked_certificates": {
      "enabled": false,
      "frequency": "weekly",
      "time": "08:00",
      "day_of_week": 1,
      "day_of_month": 1,
      "recipients": [],
      "format": "csv"
    }
  }
}
```

### Update Schedule Configuration

**Endpoint**: `PUT /api/v2/reports/schedule`

**Permission**: `write:settings`

**Request**:
```json
{
  "expiring_certificates": {
    "enabled": true,
    "frequency": "daily",
    "time": "07:00",
    "recipients": ["pki-team@example.com"],
    "format": "csv"
  },
  "compliance_status": {
    "enabled": true,
    "frequency": "weekly",
    "time": "09:00",
    "day_of_week": 1,
    "recipients": ["security@example.com"],
    "format": "json"
  }
}
```

**Validation**:
- `frequency`: `daily`, `weekly`, or `monthly`
- `time`: `HH:MM` format (00:00–23:59)
- `day_of_week`: 0–6 (0=Sunday, required for weekly)
- `day_of_month`: 1–28 (required for monthly)
- `recipients`: valid emails, max 50 per report type
- `format`: `csv` or `json` (`pdf` forced for executive_pdf)

### Send Test Report

**Endpoint**: `POST /api/v2/reports/send-test`

**Permission**: `write:settings`

**Request**:
```json
{
  "report_type": "expiring_certificates",
  "recipients": ["admin@example.com"],
  "format": "csv"
}
```

---

## 🔄 SCEP Endpoints

### List SCEP Endpoints

**Endpoint**: `GET /api/v2/scep/endpoints`

### Create a SCEP Endpoint

**Endpoint**: `POST /api/v2/scep/endpoints`

**Request**:
```json
{
  "name": "Mobile Devices",
  "description": "SCEP for iOS/Android",
  "ca_id": 2,
  "challenge_type": "dynamic",
  "challenge_password": "auto",
  "cert_type": "client",
  "validity_days": 365,
  "auto_approval": true,
  "auto_renewal": true,
  "renewal_window_days": 30
}
```

### Generate SCEP Challenge

**Endpoint**: `POST /api/v2/scep/endpoints/{id}/generate-challenge`

**Response**:
```json
{
  "success": true,
  "data": {
    "challenge": "A1B2C3D4E5F6",
    "scep_url": "https://pki.example.com:8443/scep/mobile-devices?challenge=A1B2C3D4E5F6",
    "expires_at": "2026-01-02T00:00:00Z"
  }
}
```

---

## ❌ Error Codes

| Code | Message | Description |
|------|---------|-------------|
| 200 | OK | Success |
| 201 | Created | Resource created |
| 400 | Bad Request | Invalid parameters |
| 401 | Unauthorized | Missing/invalid session or API key |
| 403 | Forbidden | Permission denied |
| 404 | Not Found | Resource not found |
| 409 | Conflict | Conflict (e.g., serial exists) |
| 422 | Unprocessable Entity | Validation failed |
| 500 | Internal Server Error | Server error |

**Error Format**:
```json
{
  "success": false,
  "error": {
    "code": "INVALID_PARAMETER",
    "message": "Invalid key size for ECDSA",
    "details": {
      "field": "key_size",
      "provided": "2048",
      "allowed": ["256", "384", "521"]
    }
  }
}
```

---

## 💡 Examples

### Python

```python
import requests

# Create a session (handles cookies automatically)
session = requests.Session()
session.verify = False  # Only for dev/test

# Login
session.post(
    'https://localhost:8443/api/v2/auth/login/password',
    json={'username': 'admin', 'password': 'your_password'}
)

# List CAs (session cookie sent automatically)
cas = session.get(
    'https://localhost:8443/api/v2/cas'
).json()

# Issue certificate
cert = session.post(
    'https://localhost:8443/api/v2/certificates',
    json={
        'ca_id': 2,
        'cert_type': 'server',
        'cn': 'api.example.com',
        'key_type': 'RSA',
        'key_size': '2048',
        'validity_days': 365
    }
).json()

print(f"Certificate serial: {cert['data']['serial_number']}")

# Alternative: Using API key (no login required)
api_response = requests.get(
    'https://localhost:8443/api/v2/cas',
    headers={'X-API-Key': 'ucm_ak_your_api_key_here'},
    verify=False
)
```

### Bash/cURL

```bash
#!/bin/bash

BASE_URL="https://localhost:8443/api/v2"

# Login and save session cookie
curl -sk -X POST "$BASE_URL/auth/login/password" \
  -H "Content-Type: application/json" \
  -c cookies.txt \
  -d '{"username":"admin","password":"your_password"}'

# List certificates with expiring status
curl -sk -b cookies.txt "$BASE_URL/certificates?status=expiring" \
  | jq '.data[] | {cn: .cn, expiry: .not_after}'

# Revoke certificate
curl -sk -X POST "$BASE_URL/certificates/123/revoke" \
  -b cookies.txt \
  -H "Content-Type: application/json" \
  -d '{"reason":"key_compromise"}' \
  | jq '.'

# Alternative: Using API key (no login/cookies needed)
curl -sk "$BASE_URL/certificates" \
  -H "X-API-Key: ucm_ak_your_api_key_here" \
  | jq '.'
```

### JavaScript/Node.js

```javascript
// Using fetch with credentials (browser) or a cookie-aware client (Node.js)

// For Node.js, use a library that handles cookies (e.g., node-fetch + tough-cookie)
// Browser example with fetch:

async function main() {
  // Login (session cookie set automatically in browser)
  await fetch('https://localhost:8443/api/v2/auth/login/password', {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    credentials: 'include',
    body: JSON.stringify({username: 'admin', password: 'your_password'})
  });

  // Create certificate (session cookie sent automatically)
  const response = await fetch('https://localhost:8443/api/v2/certificates', {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    credentials: 'include',
    body: JSON.stringify({
      ca_id: 2,
      cert_type: 'server',
      cn: 'app.example.com',
      key_type: 'ECDSA',
      key_size: 'secp256r1',
      validity_days: 90
    })
  });
  const cert = await response.json();
  console.log('Certificate created:', cert.data.serial_number);

  // Alternative: Using API key (no login required)
  const apiResponse = await fetch('https://localhost:8443/api/v2/certificates', {
    headers: {'X-API-Key': 'ucm_ak_your_api_key_here'}
  });
}

main();
```

---

## 🔗 Resources

- **OpenAPI Spec**: `/api/v2/openapi.json` (coming soon)
- **Postman Collection**: Available in `/docs/postman/`
- **Rate Limiting**: 100 req/min per IP

---

**More info**: [User Manual](User-Manual) | [Troubleshooting](Troubleshooting)
