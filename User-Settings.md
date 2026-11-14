# User Settings

**Version:** 2.254.1

## My Account

Personal settings for current user.

## Profile
- Display name
- Email address

Language and theme (3 color themes × Light/Dark = 6 variants) are chosen from the user menu at the bottom of the sidebar, or under **Settings → Appearance**, and follow the account across browsers.

## Security

### Change Password
- Current password
- New password (min 8 chars by default, configurable)
- Confirm new password
- Your other sessions are signed out; the one you changed it from stays, under a new identifier (v2.252). An administrator's password reset or 2FA reset signs out every session of the account

### 2FA / TOTP Setup
- Enable/disable two-factor authentication
- Scan QR code with authenticator app
- Verify with one-time code
- Each code is accepted once: a code already used, at a login or to disable 2FA, is refused within its 30-second step (RFC 6238, v2.252)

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
- Set expiration (a number of days)
- A key created with another API key expires no later than that key; **Regenerate** keeps the key's lifetime and refuses (409) a revoked or expired key (v2.252)

## Sessions

The page lists no sessions. `POST /api/v2/account/sessions/revoke-all` signs out the account's other sessions; the session it is sent from stays, under a new identifier. The list (`GET /api/v2/account/sessions`) and single-session revocation answer, but no session is recorded there, so the list is empty.

