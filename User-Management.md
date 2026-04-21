# User Management

**Version:** 2.127

## Overview

Manage UCM users, roles, and permissions.

## User Roles

### Administrator
- Full system access
- Create/delete users
- Manage all CAs and certificates
- System configuration

### Operator  
- Create certificates
- Revoke certificates
- View all resources
- Cannot modify system settings

### Auditor
- Read-only access with audit log visibility
- View certificates, CAs, CRLs
- Access audit logs and reports

### Viewer
- Read-only access
- View certificates, CAs, CRLs
- Cannot create or modify

### Custom
- Custom role with granular RBAC permissions
- Assigned specific `action:resource` permissions

## Creating Users

1. **Navigate to Users**
   - Admin → User Management

2. **Add User**
   - Click "Create User"
   - Enter:
     - Username
     - Email
     - Password
     - Role (admin / operator / auditor / viewer / custom)
   - ☑ Active status
   - ☑ Require password change on first login

3. **Save**
   - User receives email (if configured)
   - Can login immediately

## Multi-Factor Authentication

Users can enable:
- **TOTP / 2FA** - Time-based one-time passwords
- **WebAuthn / Passkeys** - Security keys and passkeys ([WebAuthn-Support](WebAuthn-Support))
- **mTLS** - Client certificates ([MTLS-Authentication](MTLS-Authentication))

Configure in User Settings → Security.

## User Properties

Each user record includes:
- **Username** and **Email**
- **Role** (admin / operator / auditor / viewer / custom)
- **Active status** — disabled users cannot log in
- **2FA enabled** — TOTP setup status
- **WebAuthn credentials** — registered passkeys/security keys
- **mTLS certificates** — mapped client certificates
- **API keys** — for programmatic access
- **Session history** — login timestamps and IP addresses

## API Keys

Generate API keys:
1. User → My Account → API Keys
2. Click "Generate Key"
3. Set expiration (90 days recommended)
4. Copy key (shown once!)

Use with API:
```bash
curl -H "Authorization: Bearer $TOKEN" \
  https://ucm.example.com/api/v2/cas
```

## Admin API Endpoints

Admin endpoints for user management: `/api/v2/users/*`

```bash
# List users
curl -X GET "https://ucm:8443/api/v2/users" -H "Cookie: session=..."

# Create user
curl -X POST "https://ucm:8443/api/v2/users" -H "Cookie: session=..." \
  -H "Content-Type: application/json" \
  -d '{"username":"newuser","email":"user@example.com","role":"operator","password":"..."}'

# Get user
curl -X GET "https://ucm:8443/api/v2/users/{id}" -H "Cookie: session=..."

# Update user
curl -X PUT "https://ucm:8443/api/v2/users/{id}" -H "Cookie: session=..." \
  -H "Content-Type: application/json" -d '{"role":"viewer","active":false}'

# Delete user
curl -X DELETE "https://ucm:8443/api/v2/users/{id}" -H "Cookie: session=..."
```

See [API-Reference](API-Reference) for details.
