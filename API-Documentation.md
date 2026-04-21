# API Documentation

Ultimate Certificate Manager v2.127 provides a comprehensive REST API for certificate management and automation.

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

**Permission:** `read:certificates`

**Query Parameters:**
- `status`: Filter by status (`valid`, `expired`, `revoked`, `expiring`)
- `ca_id`: Filter by CA ID
- `search`: Search by CN, serial, subject, or description
- `sort_by`: Sort field (`subject`, `issuer`, `valid_to`, `valid_from`, `created_at`, `serial_number`, `key_algo`, `status`)
- `sort_order`: Sort direction (`asc`, `desc`)
- `per_page`: Results per page (default: 20, max: 100)
- `page`: Page number (default: 1)

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "common_name": "server.example.com",
      "serial_number": "4F5E6D7C8B9A",
      "cert_type": "server",
      "status": "valid",
      "key_algo": "RSA",
      "not_before": "2024-01-01T00:00:00Z",
      "not_after": "2025-01-01T00:00:00Z",
      "days_remaining": 365,
      "issuer": "CN=Example CA,O=Example Org,C=US",
      "san_dns": ["server.example.com", "www.example.com"],
      "san_ip": [],
      "created_at": "2024-01-01T00:00:00Z"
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

**Example:**
```bash
curl -sk -b cookies.txt \
  "https://ca.example.com/api/v2/certificates?status=valid&per_page=10"
```

### Get Certificate

**Get certificate details:**

```bash
GET /api/v2/certificates/{id}
```

**Permission:** `read:certificates`

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "common_name": "server.example.com",
    "serial_number": "4F5E6D7C8B9A",
    "cert_type": "server",
    "status": "valid",
    "key_algo": "RSA",
    "key_size": 2048,
    "has_private_key": true,
    "signature_algorithm": "SHA256withRSA",
    "not_before": "2024-01-01T00:00:00Z",
    "not_after": "2025-01-01T00:00:00Z",
    "days_remaining": 365,
    "subject_dn": "CN=server.example.com,O=Example Org,C=US",
    "issuer_dn": "CN=Example CA,O=Example Org,C=US",
    "san_dns": ["server.example.com", "www.example.com"],
    "san_ip": [],
    "san_email": [],
    "san_uri": [],
    "extensions": {
      "key_usage": ["digitalSignature", "keyEncipherment"],
      "extended_key_usage": ["serverAuth"]
    },
    "pem": "-----BEGIN CERTIFICATE-----\n...",
    "created_at": "2024-01-01T00:00:00Z"
  }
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

**Permission:** `write:certificates`

**Request:**
```json
{
  "cn": "server.example.com",
  "ca_id": 1,
  "cert_type": "server",
  "validity_days": 365,
  "organization": "Example Org",
  "organizational_unit": "IT Department",
  "country": "US",
  "state": "California",
  "locality": "San Francisco",
  "san_dns": ["server.example.com", "www.example.com"],
  "san_ip": ["192.168.1.100"],
  "key_type": "RSA",
  "key_size": "4096"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Certificate issued successfully",
  "data": {
    "id": 2,
    "serial_number": "9A8B7C6D5E4F",
    "certificate_pem": "-----BEGIN CERTIFICATE-----\n...",
    "private_key_pem": "-----BEGIN PRIVATE KEY-----\n..."
  }
}
```

**Example:**
```bash
curl -sk -X POST https://ca.example.com/api/v2/certificates \
  -b cookies.txt \
  -H "Content-Type: application/json" \
  -d '{
    "cn": "server.example.com",
    "ca_id": 1,
    "cert_type": "server",
    "validity_days": 365,
    "san_dns": ["server.example.com", "www.example.com"]
  }'
```

### Revoke Certificate

**Revoke a certificate:**

```bash
POST /api/v2/certificates/{id}/revoke
```

**Permission:** `write:certificates`

**Request:**
```json
{
  "reason": "keyCompromise"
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
  "success": true,
  "message": "Certificate revoked successfully"
}
```

**Example:**
```bash
curl -sk -X POST https://ca.example.com/api/v2/certificates/1/revoke \
  -b cookies.txt \
  -H "Content-Type: application/json" \
  -d '{"reason": "keyCompromise"}'
```

### Export Certificate

**Export certificate in various formats:**

```bash
GET /api/v2/certificates/{id}/export
```

**Permission:** `read:certificates`

**Query Parameters:**
- `format`: Output format (`pem`, `der`, `pkcs12`)
- `include_key`: Include private key (true/false)
- `include_chain`: Include CA chain (true/false)
- `password`: Password for PKCS#12 (required if format=pkcs12)

**Example:**
```bash
# Export PEM bundle with key and chain
curl -sk -b cookies.txt \
  "https://ca.example.com/api/v2/certificates/1/export?format=pem&include_key=true&include_chain=true" \
  -o cert-bundle.pem

# Export PKCS#12 with password
curl -sk -b cookies.txt \
  "https://ca.example.com/api/v2/certificates/1/export?format=pkcs12&password=secret123" \
  -o cert.p12

# Using API key instead of session cookie
curl -sk -H "X-API-Key: ucm_ak_your_api_key_here" \
  "https://ca.example.com/api/v2/certificates/1/export?format=pem" \
  -o cert.pem
```

### Delete Certificate

**Delete a certificate:**

```bash
DELETE /api/v2/certificates/{id}
```

**Permission:** `delete:certificates`

**Response:** `204 No Content`

### Renew Certificate

**Renew a certificate with a new key pair:**

```bash
POST /api/v2/certificates/{id}/renew
```

**Permission:** `write:certificates`

**Request:**
```json
{
  "key_type": "RSA",
  "key_size": "2048",
  "validity_days": 365
}
```

### Import Certificate

**Import a certificate from file:**

```bash
POST /api/v2/certificates/import
```

**Permission:** `write:certificates`

Upload a certificate file (PEM, DER, or PKCS#12) as multipart form data, with optional private key.

### Certificate Statistics

**Get certificate statistics:**

```bash
GET /api/v2/certificates/stats
```

**Permission:** `read:certificates`

**Response:**
```json
{
  "success": true,
  "data": {
    "total": 150,
    "valid": 120,
    "expiring": 10,
    "expired": 15,
    "revoked": 5
  }
}
```

### Bulk Operations

**Bulk revoke:**

```bash
POST /api/v2/certificates/bulk/revoke
```

**Permission:** `write:certificates`

**Request:**
```json
{
  "ids": [1, 2, 3],
  "reason": "superseded"
}
```

**Bulk delete:**

```bash
POST /api/v2/certificates/bulk/delete
```

**Permission:** `delete:certificates`

**Request:**
```json
{
  "ids": [1, 2, 3]
}
```

**Bulk export:**

```bash
POST /api/v2/certificates/bulk/export
```

**Permission:** `read:certificates`

**Request:**
```json
{
  "ids": [1, 2, 3],
  "format": "pem"
}
```

## Certificate Authorities

### List CAs

**Get all certificate authorities:**

```bash
GET /api/v2/cas
```

**Permission:** `read:cas`

**Query Parameters:**
- `page`: Page number (default: 1)
- `per_page`: Results per page (default: 20)
- `search`: Search by name or subject
- `type`: Filter by type (`root`, `intermediate`)

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "common_name": "Example Root CA",
      "type": "root",
      "status": "active",
      "key_type": "RSA",
      "key_size": 4096,
      "not_before": "2024-01-01T00:00:00Z",
      "not_after": "2034-01-01T00:00:00Z",
      "issued_certs": 45,
      "created_at": "2024-01-01T00:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "per_page": 20,
    "total": 3,
    "pages": 1
  }
}
```

**Example:**
```bash
curl -sk -b cookies.txt \
  https://ca.example.com/api/v2/cas
```

### Get CA Details

**Get a single CA with details:**

```bash
GET /api/v2/cas/{id}
```

**Permission:** `read:cas`

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "common_name": "Example Root CA",
    "organization": "Example Org",
    "country": "US",
    "serial_number": "1A2B3C4D5E6F",
    "type": "root",
    "parent_ca_id": null,
    "status": "active",
    "key_type": "RSA",
    "key_size": 4096,
    "not_before": "2024-01-01T00:00:00Z",
    "not_after": "2034-01-01T00:00:00Z",
    "subject_dn": "CN=Example Root CA,O=Example Org,C=US",
    "issuer_dn": "CN=Example Root CA,O=Example Org,C=US",
    "certificate_pem": "-----BEGIN CERTIFICATE-----\n...",
    "crl_url": "http://pki.example.com/crl/1.crl",
    "ocsp_url": "http://ocsp.example.com",
    "issued_certificates": 45,
    "revoked_certificates": 2,
    "created_at": "2024-01-01T00:00:00Z"
  }
}
```

### Create CA

**Create a new certificate authority:**

```bash
POST /api/v2/cas
```

**Permission:** `write:cas`

**Request:**
```json
{
  "type": "intermediate",
  "parentCAId": 1,
  "commonName": "My Issuing CA",
  "organization": "Example Org",
  "organizationalUnit": "PKI Services",
  "country": "US",
  "state": "California",
  "locality": "San Francisco",
  "keyAlgo": "RSA",
  "keySize": "4096",
  "validityYears": 10
}
```

**Response:**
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

### Update CA

**Update CA settings:**

```bash
PATCH /api/v2/cas/{id}
```

**Permission:** `write:cas`

**Request (all fields optional):**
```json
{
  "name": "Updated CA Name",
  "ocsp_enabled": true,
  "ocsp_url": "http://ocsp.example.com",
  "cdp_enabled": true,
  "cdp_url": "http://pki.example.com/crl/1.crl",
  "is_active": true
}
```

### Delete CA

**Delete a certificate authority:**

```bash
DELETE /api/v2/cas/{id}
```

**Permission:** `delete:cas`

**Response:** `204 No Content`

> **Note:** CAs with issued certificates cannot be deleted. Delete or revoke all issued certificates first.

### Export CA

**Export CA certificate:**

```bash
GET /api/v2/cas/{id}/export
```

**Permission:** `read:cas`

**Query Parameters:**
- `format`: Output format (`pem`, `der`, `pkcs12`, `pfx`, `key`)
- `include_key`: Include private key (true/false)
- `include_chain`: Include CA chain (true/false)
- `password`: Password for PKCS#12 (required if include_key=true)

### Import CA

**Import CA from file:**

```bash
POST /api/v2/cas/import
```

**Permission:** `write:cas`

Supports PEM, DER, PKCS#12, and PKCS#7 formats via file upload or pasted PEM content.

### Export All CAs

**Bulk export all CA certificates:**

```bash
GET /api/v2/cas/export
```

**Permission:** `read:cas`

**Query Parameters:**
- `format`: Output format (`pem`, `pkcs7`, `p7b`)

### List CA Certificates

**List certificates issued by a specific CA:**

```bash
GET /api/v2/cas/{id}/certificates
```

**Permission:** `read:certificates`

**Query Parameters:**
- `page`: Page number
- `per_page`: Results per page

### Bulk Delete CAs

```bash
POST /api/v2/cas/bulk/delete
```

**Permission:** `delete:cas`

**Request:**
```json
{
  "ids": [1, 2, 3]
}
```

### Bulk Export CAs

```bash
POST /api/v2/cas/bulk/export
```

**Permission:** `read:cas`

**Request:**
```json
{
  "ids": [1, 2, 3],
  "format": "pem"
}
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
  "success": true,
  "data": {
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
  "success": true,
  "data": [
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

### Get SCEP Configuration

**Get SCEP service configuration:**

```bash
GET /api/v2/scep/config
```

**Permission:** `read:scep`

**Response:**
```json
{
  "success": true,
  "data": {
    "enabled": true,
    "url": "https://ca.example.com/scep",
    "ca_id": 1,
    "ca_ident": "scep-ca",
    "auto_approve": false,
    "challenge_validity": 3600
  }
}
```

### Update SCEP Configuration

**Update SCEP service configuration:**

```bash
PATCH /api/v2/scep/config
```

**Permission:** `write:scep`

**Request (all fields optional):**
```json
{
  "enabled": true,
  "url": "https://ca.example.com/scep",
  "ca_id": 1,
  "ca_ident": "scep-ca",
  "auto_approve": false,
  "challenge_validity": 3600
}
```

### List SCEP Requests

**Get SCEP certificate requests:**

```bash
GET /api/v2/scep/requests
```

**Permission:** `read:scep`

**Query Parameters:**
- `status`: Filter by status (optional)

### Approve SCEP Request

```bash
POST /api/v2/scep/{request_id}/approve
```

**Permission:** `write:scep`

### Reject SCEP Request

```bash
POST /api/v2/scep/{request_id}/reject
```

**Permission:** `write:scep`

**Request:**
```json
{
  "reason": "Unauthorized device"
}
```

### SCEP Statistics

```bash
GET /api/v2/scep/stats
```

**Permission:** `read:scep`

**Response:**
```json
{
  "success": true,
  "data": {
    "total": 42,
    "pending": 2,
    "approved": 38,
    "rejected": 2
  }
}
```

### Get SCEP Challenge

```bash
GET /api/v2/scep/challenge/{ca_id}
```

**Permission:** `read:scep`

### Regenerate SCEP Challenge

```bash
POST /api/v2/scep/challenge/{ca_id}/regenerate
```

**Permission:** `write:scep`

## OCSP Status

### OCSP Statistics

**Get OCSP responder stats:**

```bash
GET /api/v2/ocsp/stats
```

**Permission:** `read:certificates`

**Response:**
```json
{
  "success": true,
  "data": {
    "total_queries": 1523,
    "queries_24h": 89,
    "good_responses": 1520,
    "revoked_responses": 3,
    "unknown_responses": 0,
    "average_response_time": "12ms"
  }
}
```

### OCSP Service Status

**Get OCSP service status:**

```bash
GET /api/v2/ocsp/status
```

**Permission:** `read:certificates`

## Users

### List Users (Admin only)

**Get all users:**

```bash
GET /api/v2/users
```

**Response:**
```json
{
  "success": true,
  "data": [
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

## Dashboard & Statistics

### Dashboard Stats

**Get dashboard statistics (authenticated):**

```bash
GET /api/v2/dashboard/stats
```

**Response:**
```json
{
  "success": true,
  "data": {
    "total_cas": 3,
    "total_certificates": 150,
    "expiring_certificates": 10,
    "revoked_certificates": 5,
    "valid_certificates": 120
  }
}
```

### Overview Stats

**Get public overview stats (no auth required, used on login page):**

```bash
GET /api/v2/stats/overview
```

**Response:**
```json
{
  "success": true,
  "data": {
    "total_cas": 3,
    "total_certificates": 150,
    "version": "2.127"
  }
}
```

### Recent CAs

```bash
GET /api/v2/dashboard/recent-cas
```

**Permission:** `read:cas`

**Query Parameters:**
- `limit`: Number of results (default: 5)

### Expiring Certificates

```bash
GET /api/v2/dashboard/expiring-certs
```

**Permission:** `read:certificates`

**Query Parameters:**
- `limit`: Number of results (default: 10)

### Recent Activity

```bash
GET /api/v2/dashboard/activity
```

**Query Parameters:**
- `limit`: Number of results (default: 20)

### Certificate Trend

**Get certificate issuance/revocation trend:**

```bash
GET /api/v2/dashboard/certificate-trend
```

**Query Parameters:**
- `days`: Number of days (1–90, default: 7)

### System Status

**Get system services status (no auth required):**

```bash
GET /api/v2/dashboard/system-status
```

## CRL & Revocation

### List CRLs

**Get latest base CRL per CA:**

```bash
GET /api/v2/crl
```

**Permission:** `read:crl`

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "ca_id": 1,
      "ca_name": "Example Root CA",
      "last_update": "2024-01-15T00:00:00Z",
      "next_update": "2024-01-16T00:00:00Z",
      "entries_count": 3,
      "delta_enabled": true
    }
  ]
}
```

### Get CRL for CA

**Get base CRL for a specific CA:**

```bash
GET /api/v2/crl/{ca_id}
```

**Permission:** `read:crl`

**Example:**
```bash
curl -sk -b cookies.txt \
  https://ca.example.com/api/v2/crl/1
```

### Regenerate CRL

**Force CRL regeneration for a CA:**

```bash
POST /api/v2/crl/{ca_id}/regenerate
```

**Permission:** `write:crl`

### Auto-Regeneration

**Enable/disable automatic CRL regeneration:**

```bash
POST /api/v2/crl/{ca_id}/auto-regen
```

**Permission:** `write:crl`

**Request:**
```json
{
  "enabled": true
}
```

### Delta CRL

**Get latest delta CRL for a CA:**

```bash
GET /api/v2/crl/{ca_id}/delta
```

**Permission:** `read:crl`

**Force delta CRL regeneration:**

```bash
POST /api/v2/crl/{ca_id}/delta/regenerate
```

**Permission:** `write:crl`

**Configure delta CRL settings:**

```bash
POST /api/v2/crl/{ca_id}/delta-config
```

**Permission:** `write:crl`

**Request:**
```json
{
  "enabled": true,
  "interval": 6
}
```

`interval` is in hours (1–168).

## Certificate Discovery

### List Discovered Certificates

**Get discovered certificates:**

```bash
GET /api/v2/discovery
```

**Permission:** `read:certificates`

**Query Parameters:**
- `limit`: Results per page
- `offset`: Pagination offset
- `profile_id`: Filter by scan profile
- `status`: Filter by status

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "hostname": "server.example.com",
      "port": 443,
      "common_name": "server.example.com",
      "issuer": "Let's Encrypt",
      "not_after": "2024-06-01T00:00:00Z",
      "days_remaining": 120,
      "status": "valid"
    }
  ]
}
```

### Discovery Statistics

```bash
GET /api/v2/discovery/stats
```

**Permission:** `read:certificates`

### Get Discovered Certificate Details

```bash
GET /api/v2/discovery/{id}
```

**Permission:** `read:certificates`

### Delete Discovered Certificate

```bash
DELETE /api/v2/discovery/{id}
```

**Permission:** `delete:certificates`

### Delete All Discovered Certificates

```bash
DELETE /api/v2/discovery
```

**Permission:** `admin:system`

**Query Parameters:**
- `profile_id`: Only delete certificates from this profile (optional)

### Export Discovered Certificates

```bash
GET /api/v2/discovery/export
```

**Permission:** `read:certificates`

**Query Parameters:**
- `format`: `csv` or `json`
- `profile_id`: Filter by profile
- `status`: Filter by status

### Scan Profiles

**List scan profiles:**

```bash
GET /api/v2/discovery/profiles
```

**Permission:** `read:certificates`

**Create scan profile:**

```bash
POST /api/v2/discovery/profiles
```

**Permission:** `admin:system`

**Request:**
```json
{
  "name": "Production Servers",
  "targets": ["10.0.1.0/24", "web.example.com"],
  "ports": [443, 8443],
  "timeout": 10,
  "max_workers": 50,
  "resolve_dns": true
}
```

**Update scan profile:**

```bash
PUT /api/v2/discovery/profiles/{profile_id}
```

**Permission:** `admin:system`

**Delete scan profile:**

```bash
DELETE /api/v2/discovery/profiles/{profile_id}
```

**Permission:** `admin:system`

### Trigger Scan

**Scan using a saved profile:**

```bash
POST /api/v2/discovery/profiles/{profile_id}/scan
```

**Permission:** `admin:system`

**Ad-hoc scan (no saved profile):**

```bash
POST /api/v2/discovery/scan
```

**Permission:** `admin:system`

**Request:**
```json
{
  "targets": ["192.168.1.0/24"],
  "ports": [443],
  "timeout": 10,
  "max_workers": 50,
  "resolve_dns": true
}
```

### Scan History

**List scan runs:**

```bash
GET /api/v2/discovery/runs
```

**Permission:** `read:certificates`

**Query Parameters:**
- `limit`, `offset`: Pagination
- `profile_id`: Filter by profile

**Get scan run details:**

```bash
GET /api/v2/discovery/runs/{run_id}
```

**Permission:** `read:certificates`

## Error Responses

All API errors follow a standard format:

**Error Response:**
```json
{
  "success": false,
  "error": "Missing required field: cn"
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

**Rate Limit Exceeded:**
```json
{
  "success": false,
  "error": "Too many requests. Try again later."
}
```

## Pagination

**Query Parameters:**
- `page`: Page number (default: 1)
- `per_page`: Results per page (default: 20, max: 100)

**Paginated responses include a `pagination` object:**
```json
{
  "success": true,
  "data": [...],
  "pagination": {
    "page": 1,
    "per_page": 20,
    "total": 150,
    "pages": 8
  }
}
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
    'cn': 'server.example.com',
    'ca_id': 1,
    'cert_type': 'server',
    'validity_days': 365,
    'san_dns': ['server.example.com', 'www.example.com']
}
response = session.post(
    'https://ca.example.com/api/v2/certificates',
    json=cert_data
)
certificate = response.json()

# Save certificate
with open('server.crt', 'w') as f:
    f.write(certificate['data']['certificate_pem'])
with open('server.key', 'w') as f:
    f.write(certificate['data']['private_key_pem'])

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
    cn: 'server.example.com',
    ca_id: 1,
    cert_type: 'server',
    validity_days: 365,
    san_dns: ['server.example.com', 'www.example.com']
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
		"cn":          "server.example.com",
		"ca_id":       1,
		"cert_type":   "server",
		"validity_days": 365,
		"san_dns":     []string{"server.example.com", "www.example.com"},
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
