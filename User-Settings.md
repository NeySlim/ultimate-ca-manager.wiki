# User Settings

**Version:** 2.247

## My Account

Personal settings for current user.

## Profile
- Display name
- Email address
- Language preference
- Theme selection (3 color themes × Light/Dark = 6 variants)

## Security

### Change Password
- Current password
- New password (min 8 chars by default, configurable)
- Confirm new password

### 2FA / TOTP Setup
- Enable/disable two-factor authentication
- Scan QR code with authenticator app
- Verify with one-time code

### WebAuthn / Passkeys
- Register security key or passkey
- Manage registered credentials
- Remove old keys (not the last one while it is your only required second factor)
- **Security key as second factor** (since 2.243): once a key is registered, have every password login ask for one of your keys; turning it off asks for your password. With TOTP enabled or 2FA enforced, a key can already answer the second step
- **Active second factors** (since 2.243) lists the factors a password login asks for

See [WebAuthn-Support](WebAuthn-Support) for details.

### mTLS Certificates
- Upload client certificate
- View mapped certificates
- Remove certificate mapping

See [MTLS-Authentication](MTLS-Authentication) for details.

## API Keys
- Generate new API key (sent as `X-API-Key`, or `Authorization: Bearer ucm_ak_...` since 2.243)
- View active keys
- Revoke keys
- Set expiration

## Sessions

View your active and recent sessions:
- Session timestamps and IP addresses
- Browser/device information
- Revoke active sessions

