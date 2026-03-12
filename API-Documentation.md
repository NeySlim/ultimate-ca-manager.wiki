# API Documentation

Ultimate Certificate Manager v2.69 provides a comprehensive REST API for certificate management and automation.

## Overview

**Base URL:**
```
https://ca.example.com/api/v2
```

**Authentication:**
- Session cookies (from login endpoints)
- API keys via `X-API-Key` header (format: `ucm_ak_*`)

> **For automation:** Create an API key in Account → API Keys and pass it as `X-API-Key: ucm_ak_...` header. This avoids the need for session management in scripts and CI/CD pipelines.

**Content Type:**
```
Content-Type: application/json
```

## Authentication

UCM uses session-based authentication. On successful login, the server sets an HTTP-only session cookie. All subsequent requests are authenticated via that cookie. For non-interactive/automated use, API keys are supported.

### Password Login

**Authenticate with username and password:**

```bash
POST /api/v2/auth/login/password
```

**Request:**
```json
{
  "username": "admin",
  "password": "your-password"
}
```

**Response:**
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

**Example:**
```bash
# Login and save session cookie
curl -sk -X POST https://ca.example.com/api/v2/auth/login/password \
  -H "Content-Type: application/json" \
  -c cookies.txt \
  -d '{"username":"admin","password":"secret"}'
```

### mTLS Login

**Authenticate with client certificate:**

```bash
POST /api/v2/auth/login/mtls
```

### 2FA Completion

**Complete TOTP two-factor authentication:**

```bash
POST /api/v2/auth/login/2fa
```

**Request:**
```json
{
  "code": "123456"
}
```

### Verify Session

**Check if current session is valid:**

```bash
GET /api/v2/auth/verify
```

### Available Auth Methods

**Detect which authentication methods are enabled:**

```bash
GET /api/v2/auth/methods
```

### Password Reset

**Request password reset:**

```bash
POST /api/v2/auth/forgot-password
```

**Complete password reset:**

```bash
POST /api/v2/auth/reset-password
```

### Logout

**End session:**

```bash
POST /api/v2/auth/logout
```

**Example:**
```bash
curl -sk -X POST https://ca.example.com/api/v2/auth/logout \
  -b cookies.txt
```

### API Key Authentication

For automation and CI/CD, use an API key instead of session cookies:

```bash
curl -sk https://ca.example.com/api/v2/certificates \
  -H "X-API-Key: ucm_ak_your_api_key_here"
```

## Certificates

### List Certificates

**Get all certificates:**

```bash
GET /api/v2/certificates
```

**Query Parameters:**
- `status`: Filter by status (valid, expired, revoked)
- `type`: Filter by type (server, client, ca)
- `limit`: Results per page (default: 50)
- `offset`: Pagination offset

**Response:**
```json
{
  "certificates": [
    {
      "id": 1,
      "common_name": "server.example.com",
      "serial_number": "01",
      "type": "server",
      "status": "valid",
      "not_before": "2024-01-01T00:00:00Z",
      "not_after": "2025-01-01T00:00:00Z",
      "issuer": "Example CA",
      "subject_alt_names": ["server.example.com", "www.example.com"],
      "created_at": "2024-01-01T00:00:00Z"
    }
  ],
  "total": 1,
  "limit": 50,
  "offset": 0
}
```

**Example:**
```bash
curl -sk -b cookies.txt \
  https://ca.example.com/api/v2/certificates?status=valid&limit=10
```

### Get Certificate

**Get certificate details:**

```bash
GET /api/v2/certificates/{id}
```

**Response:**
```json
{
  "id": 1,
  "common_name": "server.example.com",
  "serial_number": "01",
  "type": "server",
  "status": "valid",
  "not_before": "2024-01-01T00:00:00Z",
  "not_after": "2025-01-01T00:00:00Z",
  "issuer": "Example CA",
  "subject": {
    "CN": "server.example.com",
    "O": "Example Org",
    "C": "US"
  },
  "subject_alt_names": ["server.example.com", "www.example.com"],
  "key_usage": ["digitalSignature", "keyEncipherment"],
  "extended_key_usage": ["serverAuth"],
  "pem": "-----BEGIN CERTIFICATE-----\n...",
  "created_at": "2024-01-01T00:00:00Z",
  "created_by": "admin"
}
```

**Example:**
```bash
curl -sk -b cookies.txt \
  https://ca.example.com/api/v2/certificates/1
```

### Create Certificate

**Issue new certificate:**

```bash
POST /api/v2/certificates
```

**Request:**
```json
{
  "common_name": "server.example.com",
  "type": "server",
  "validity_days": 365,
  "subject": {
    "O": "Example Org",
    "OU": "IT Department",
    "C": "US",
    "ST": "California",
    "L": "San Francisco"
  },
  "subject_alt_names": [
    "server.example.com",
    "www.example.com",
    "IP:192.168.1.100"
  ],
  "key_type": "rsa",
  "key_size": 4096,
  "key_usage": ["digitalSignature", "keyEncipherment"],
  "extended_key_usage": ["serverAuth", "clientAuth"],
  "ocsp_must_staple": false
}
```

**Response:**
```json
{
  "id": 2,
  "common_name": "server.example.com",
  "serial_number": "02",
  "certificate": "-----BEGIN CERTIFICATE-----\n...",
  "private_key": "-----BEGIN PRIVATE KEY-----\n...",
  "chain": "-----BEGIN CERTIFICATE-----\n...",
  "created_at": "2024-01-01T00:00:00Z"
}
```

**Example:**
```bash
curl -sk -X POST https://ca.example.com/api/v2/certificates \
  -b cookies.txt \
  -H "Content-Type: application/json" \
  -d '{
    "common_name": "server.example.com",
    "type": "server",
    "validity_days": 365,
    "subject_alt_names": ["server.example.com", "www.example.com"]
  }'
```

### Revoke Certificate

**Revoke a certificate:**

```bash
POST /api/v2/certificates/{id}/revoke
```

**Request:**
```json
{
  "reason": "keyCompromise",
  "reason_text": "Private key was exposed"
}
```

**Revocation Reasons:**
- `unspecified`
- `keyCompromise`
- `cACompromise`
- `affiliationChanged`
- `superseded`
- `cessationOfOperation`
- `certificateHold`

**Response:**
```json
{
  "id": 1,
  "serial_number": "01",
  "status": "revoked",
  "revocation_date": "2024-01-15T00:00:00Z",
  "revocation_reason": "keyCompromise"
}
```

**Example:**
```bash
curl -sk -X POST https://ca.example.com/api/v2/certificates/1/revoke \
  -b cookies.txt \
  -H "Content-Type: application/json" \
  -d '{"reason": "keyCompromise"}'
```

### Download Certificate

**Download certificate files:**

```bash
GET /api/v2/certificates/{id}/download
```

**Query Parameters:**
- `format`: Output format (pem, der, pfx, p12)
- `include_key`: Include private key (true/false)
- `include_chain`: Include CA chain (true/false)
- `password`: Password for PKCS#12 (if format=pfx/p12)

**Example:**
```bash
# Download PEM bundle with key and chain
curl -sk -b cookies.txt \
  "https://ca.example.com/api/v2/certificates/1/download?format=pem&include_key=true&include_chain=true" \
  -o cert-bundle.pem

# Download PKCS#12 with password
curl -sk -b cookies.txt \
  "https://ca.example.com/api/v2/certificates/1/download?format=p12&password=secret123" \
  -o cert.p12

# Using API key instead of session cookie
curl -sk -H "X-API-Key: ucm_ak_your_api_key_here" \
  "https://ca.example.com/api/v2/certificates/1/download?format=pem" \
  -o cert.pem
```

## Certificate Authority

### Get CA Information

**Get CA certificate and details:**

```bash
GET /api/v2/ca
```

**Response:**
```json
{
  "common_name": "Example Root CA",
  "serial_number": "00",
  "not_before": "2024-01-01T00:00:00Z",
  "not_after": "2034-01-01T00:00:00Z",
  "subject": {
    "CN": "Example Root CA",
    "O": "Example Org",
    "C": "US"
  },
  "key_type": "rsa",
  "key_size": 4096,
  "certificate": "-----BEGIN CERTIFICATE-----\n...",
  "chain": "-----BEGIN CERTIFICATE-----\n..."
}
```

### Get CRL

**Download Certificate Revocation List:**

```bash
GET /api/v2/ca/crl
```

**Query Parameters:**
- `format`: Output format (pem, der)

**Example:**
```bash
curl -sk -b cookies.txt \
  https://ca.example.com/api/v2/ca/crl > ca.crl
```

## ACME Integration

### ACME Account Statistics

**Get ACME account stats:**

```bash
GET /api/v2/acme/stats
```

**Response:**
```json
{
  "total_accounts": 5,
  "total_orders": 23,
  "active_orders": 2,
  "certificates_issued": 21,
  "recent_orders": [
    {
      "id": 1,
      "status": "valid",
      "identifiers": ["example.com"],
      "created": "2024-01-01T00:00:00Z"
    }
  ]
}
```

### List ACME Accounts

**Get all ACME accounts:**

```bash
GET /api/v2/acme/accounts
```

**Response:**
```json
{
  "accounts": [
    {
      "id": 1,
      "kid": "https://ca.example.com/acme/acct/1",
      "status": "valid",
      "contact": ["mailto:admin@example.com"],
      "created_at": "2024-01-01T00:00:00Z",
      "certificates_count": 5
    }
  ]
}
```

## SCEP Integration

### List SCEP Profiles

**Get SCEP enrollment profiles:**

```bash
GET /api/v2/scep/profiles
```

**Response:**
```json
{
  "profiles": [
    {
      "id": 1,
      "name": "ios-devices",
      "challenge": "secret123",
      "validity_days": 365,
      "certificate_type": "client",
      "enabled": true,
      "enrollments_count": 42
    }
  ]
}
```

### Create SCEP Profile

**Create new SCEP enrollment profile:**

```bash
POST /api/v2/scep/profiles
```

**Request:**
```json
{
  "name": "android-devices",
  "challenge": "secret-challenge",
  "validity_days": 365,
  "certificate_type": "client",
  "key_usage": ["digitalSignature"],
  "subject_template": {
    "O": "Example Org",
    "OU": "Mobile Devices"
  }
}
```

## OCSP Status

### OCSP Statistics

**Get OCSP responder stats:**

```bash
GET /api/v2/ocsp/stats
```

**Response:**
```json
{
  "total_queries": 1523,
  "queries_24h": 89,
  "good_responses": 1520,
  "revoked_responses": 3,
  "unknown_responses": 0,
  "average_response_time": "12ms"
}
```

## Users

### List Users (Admin only)

**Get all users:**

```bash
GET /api/v2/users
```

**Response:**
```json
{
  "users": [
    {
      "id": 1,
      "username": "admin",
      "email": "admin@example.com",
      "role": "admin",
      "created_at": "2024-01-01T00:00:00Z",
      "last_login": "2024-01-15T12:00:00Z",
      "webauthn_enabled": true
    }
  ]
}
```

### Create User (Admin only)

**Create new user:**

```bash
POST /api/v2/users
```

**Request:**
```json
{
  "username": "operator",
  "email": "operator@example.com",
  "password": "secure-password",
  "role": "operator"
}
```

## System

### System Health

**Get system status:**

```bash
GET /api/v2/health
```

**Response:**
```json
{
  "status": "healthy",
  "database": "connected",
  "ca_available": true,
  "version": "2.50",
  "uptime": 86400,
  "certificates": {
    "total": 45,
    "expiring_30d": 3
  }
}
```

### System Statistics

**Get system stats:**

```bash
GET /api/v2/stats
```

**Response:**
```json
{
  "certificates": {
    "total": 45,
    "valid": 42,
    "expired": 2,
    "revoked": 1,
    "by_type": {
      "server": 20,
      "client": 23,
      "ca": 2
    }
  },
  "acme": {
    "accounts": 5,
    "orders": 23,
    "certificates": 21
  },
  "scep": {
    "profiles": 2,
    "enrollments": 42
  },
  "ocsp": {
    "queries_24h": 89
  }
}
```

## Error Responses

**Standard Error Format:**
```json
{
  "error": "invalid_request",
  "message": "Missing required field: common_name",
  "status_code": 400
}
```

**HTTP Status Codes:**
- `200` - Success
- `201` - Created
- `400` - Bad Request
- `401` - Unauthorized (invalid/missing session or API key)
- `403` - Forbidden (insufficient permissions)
- `404` - Not Found
- `409` - Conflict (duplicate resource)
- `422` - Unprocessable Entity (validation error)
- `500` - Internal Server Error

## Rate Limiting

**Default Limits:**
- Authentication: 5 requests/minute
- API endpoints: 100 requests/hour
- Certificate creation: 10 requests/minute

**Rate Limit Headers:**
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1704067200
```

**Rate Limit Exceeded:**
```json
{
  "error": "rate_limit_exceeded",
  "message": "Too many requests. Try again in 3600 seconds.",
  "status_code": 429,
  "retry_after": 3600
}
```

## Pagination

**Query Parameters:**
- `limit`: Results per page (default: 50, max: 100)
- `offset`: Pagination offset (default: 0)

**Response Headers:**
```
X-Total-Count: 150
X-Page-Limit: 50
X-Page-Offset: 0
Link: <https://ca.example.com/api/v2/certificates?limit=50&offset=50>; rel="next"
```

## Code Examples

### Python

```python
import requests

# Login and create a session
session = requests.Session()
session.verify = False  # Only for dev/test with self-signed certs

response = session.post(
    'https://ca.example.com/api/v2/auth/login/password',
    json={'username': 'admin', 'password': 'secret'}
)

# Session cookie is automatically stored and sent with subsequent requests

# Create certificate
cert_data = {
    'common_name': 'server.example.com',
    'type': 'server',
    'validity_days': 365,
    'subject_alt_names': ['server.example.com', 'www.example.com']
}
response = session.post(
    'https://ca.example.com/api/v2/certificates',
    json=cert_data
)
certificate = response.json()

# Save certificate
with open('server.crt', 'w') as f:
    f.write(certificate['certificate'])
with open('server.key', 'w') as f:
    f.write(certificate['private_key'])

# Alternative: Using API key (no login required)
api_headers = {'X-API-Key': 'ucm_ak_your_api_key_here'}
response = requests.get(
    'https://ca.example.com/api/v2/certificates',
    headers=api_headers,
    verify=False
)
```

### JavaScript

```javascript
// Login and use session cookie
const response = await fetch('https://ca.example.com/api/v2/auth/login/password', {
  method: 'POST',
  headers: {'Content-Type': 'application/json'},
  credentials: 'include',  // Include cookies
  body: JSON.stringify({username: 'admin', password: 'secret'})
});

// Create certificate (session cookie sent automatically)
const certResponse = await fetch('https://ca.example.com/api/v2/certificates', {
  method: 'POST',
  headers: {'Content-Type': 'application/json'},
  credentials: 'include',
  body: JSON.stringify({
    common_name: 'server.example.com',
    type: 'server',
    validity_days: 365,
    subject_alt_names: ['server.example.com', 'www.example.com']
  })
});
const certificate = await certResponse.json();

// Alternative: Using API key (no login required)
const apiResponse = await fetch('https://ca.example.com/api/v2/certificates', {
  headers: {'X-API-Key': 'ucm_ak_your_api_key_here'}
});
```

### Go

```go
package main

import (
	"bytes"
	"crypto/tls"
	"encoding/json"
	"net/http"
	"net/http/cookiejar"
)

func main() {
	// Create HTTP client with cookie jar for session management
	jar, _ := cookiejar.New(nil)
	client := &http.Client{
		Jar: jar,
		Transport: &http.Transport{
			TLSClientConfig: &tls.Config{InsecureSkipVerify: true}, // dev only
		},
	}

	// Login
	loginData := map[string]string{
		"username": "admin",
		"password": "secret",
	}
	body, _ := json.Marshal(loginData)
	client.Post(
		"https://ca.example.com/api/v2/auth/login/password",
		"application/json",
		bytes.NewBuffer(body),
	)
	// Session cookie is stored in the jar automatically

	// Create certificate (session cookie sent automatically)
	certData := map[string]interface{}{
		"common_name":        "server.example.com",
		"type":               "server",
		"validity_days":      365,
		"subject_alt_names":  []string{"server.example.com", "www.example.com"},
	}
	body, _ = json.Marshal(certData)
	req, _ := http.NewRequest(
		"POST",
		"https://ca.example.com/api/v2/certificates",
		bytes.NewBuffer(body),
	)
	req.Header.Set("Content-Type", "application/json")
	client.Do(req)

	// Alternative: Using API key (no session needed)
	req, _ = http.NewRequest("GET", "https://ca.example.com/api/v2/certificates", nil)
	req.Header.Set("X-API-Key", "ucm_ak_your_api_key_here")
	client.Do(req)
}
```

## Reports

### List Report Types

**Get all available report types:**

```bash
GET /api/v2/reports/types
```

**Permission:** `read:audit`

### Generate & Download Reports

**Generate a report on-demand:**

```bash
POST /api/v2/reports/generate
```

**Request:**
```json
{
  "report_type": "expiring_certificates",
  "format": "csv"
}
```

**Download a report directly:**

```bash
GET /api/v2/reports/download/{report_type}?format=csv
```

**Available report types:**
- `expiring_certificates` — Certificates expiring within specified days
- `revoked_certificates` — All revoked certificates with revocation details
- `ca_hierarchy` — CA structure and per-CA statistics
- `audit_summary` — Security events and user activity summary
- `compliance_status` — Policy compliance and violation summary
- `certificate_inventory` — Complete certificate list with status

**Permission:** `read:audit`, `export:audit`

**Example:**
```bash
curl -sk -b cookies.txt \
  "https://ca.example.com/api/v2/reports/download/expiring_certificates?format=csv" \
  -o expiring-certs.csv
```

### Executive PDF Report

**Download executive PDF report:**

```bash
GET /api/v2/reports/executive-pdf
```

Returns a comprehensive PDF with cover page, executive summary, risk assessment, certificate inventory, compliance status, lifecycle analysis, CA infrastructure, and recommendations.

**Response:** Binary PDF (`Content-Type: application/pdf`)

**Permission:** `read:audit`, `export:audit`

**Example:**
```bash
curl -sk -b cookies.txt \
  https://ca.example.com/api/v2/reports/executive-pdf \
  -o ucm-executive-report.pdf
```

### Report Schedule

**Get schedule configuration:**

```bash
GET /api/v2/reports/schedule
```

**Update schedule configuration:**

```bash
PUT /api/v2/reports/schedule
```

**Request:**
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

**Schedule fields:**
- `enabled` (bool) — Enable/disable scheduling
- `frequency` — `daily`, `weekly`, or `monthly`
- `time` — `HH:MM` format (24-hour)
- `day_of_week` — 0–6 (0=Sunday, for weekly)
- `day_of_month` — 1–28 (for monthly)
- `recipients` — Array of email addresses (max 50)
- `format` — `csv`, `json`, or `pdf` (executive only)

**Permission:** `read:audit` (GET), `write:settings` (PUT)

### Send Test Report

**Verify email configuration:**

```bash
POST /api/v2/reports/send-test
```

**Request:**
```json
{
  "report_type": "expiring_certificates",
  "recipients": ["admin@example.com"],
  "format": "csv"
}
```

**Permission:** `write:settings`

## See Also

- [ACME Support](ACME-Support.md) - ACME protocol integration
- [SCEP Server](SCEP-Server.md) - SCEP enrollment
- [Security](Security.md) - API security best practices
- [Configuration](Configuration.md) - API configuration options
