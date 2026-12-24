# WebAuthn / FIDO2 Support

**Version:** 3.7  
**Status:** ✅ Production Ready  
**Standard:** [W3C WebAuthn](https://www.w3.org/TR/webauthn/)

---

## Overview

UCM supports **passwordless login** using WebAuthn/FIDO2 security keys and biometrics. Login with YubiKey, Touch ID, Windows Hello, or fingerprint sensors. A registered key can also be the **second factor after a password**, and it unlocks a locked session.

### What is WebAuthn?

**Web Authentication API (WebAuthn)** enables strong, phishing-resistant authentication using:
- Hardware security keys (YubiKey, Titan Key, SoloKey)
- Biometric sensors (Touch ID, Windows Hello, fingerprint)
- Platform authenticators (built into devices)

---

## Features

### Passwordless Login
- No password typed at login
- Phishing-resistant (credential bound to domain)
- Passwordless sign-in and unlocking a locked session require user verification (PIN or biometric): a key that cannot verify its user does not sign in alone
- Works across devices

### Multi-Factor Support
- WebAuthn is a **login method on its own**: a successful security-key login opens a full session, without a password
- It is also a **second factor after a password**, next to the TOTP code and recovery codes (see [Second factor after a password](#second-factor-after-a-password))
- Multiple credentials per user
- Backup (recovery) codes belong to TOTP, not to WebAuthn: they are generated when TOTP is enabled, stored hashed and usable once each. The sign-in and unlock screens take them through **Use a backup code** (3.12)

### Supported Authenticators
- **USB Security Keys**: YubiKey, Titan, SoloKey
- **NFC Keys**: Tap-to-login on mobile
- **Biometrics**: Touch ID, Face ID, Windows Hello
- **Platform**: Built-in TPM authenticators

---

## Setup

### Enable WebAuthn

1. **Navigate to My Account**
   - Open the account menu (your initials, top right) → **My Account**, then **Security**
   - Find the **Security Keys (WebAuthn/FIDO2)** section

2. **Register Security Key**
   - Click **Add Key**
   - Insert key or prepare biometric
   - Follow browser prompts
   - Give it a friendly name (e.g., "YubiKey 5")

3. **Test Login**
   - Sign out
   - On the sign-in page, enter your username and choose **Security key** among the other ways in
   - Insert/touch key when prompted

### Second factor after a password

- With TOTP enabled, or with 2FA enforced by an administrator, a password login can be completed with a registered key instead of a code: choose **Use a security key** at the second step
- Without enforcement, turn on **Security key as second factor** in **My Account** once a key is registered: every password login then asks for one of your keys. Keys used only for passwordless login change nothing until you do. Turning it off asks for your password (local accounts)
- The last second factor cannot be removed while one is required: TOTP cannot be disabled, and the last enabled key cannot be removed or disabled, when that would leave neither. An administrator who resets a user's 2FA (`POST /api/v2/users/{id}/reset-2fa`) clears TOTP and turns the key second factor off; registered keys stay. See [Lost keys](#lost-keys) to remove one
- A key that became the second factor stays one when an administrator later lifts enforcement
- Failures with a code or a key count toward the same 2FA lockout. The attempts are counted in the database, so the lockout applies on every node and survives a restart
- Confirming or disabling TOTP, regenerating recovery codes, adding, removing, enabling or disabling a key (an administrator's change included) and turning the key second factor on or off close the account's other sessions
- Under enforced 2FA without TOTP, turning off the security key as second factor is refused (403, `last_second_factor`), as removing the last key is

---

## Registration Process

### Step 1: Initiate Registration

Click **Add Key** in My Account → Security.

### Step 2: Browser Prompt

Browser will ask to:
1. Insert security key (if USB)
2. Touch sensor to verify presence
3. Enter PIN (if key requires it)
4. Approve registration

### Step 3: Name Credential

Give it a memorable name:
- ✅ "YubiKey 5 - Office"
- ✅ "MacBook Touch ID"
- ✅ "Windows Hello"  
- ❌ "Key1" (not descriptive)

### Step 4: Credential Stored

Credential is now registered and ready to use!

---

## Login with WebAuthn

### Primary Authentication

1. **Go to the UCM sign-in page** and **enter your username**
2. **Choose "Security key"** (WebAuthn, for the username entered) among the other ways in
3. **Insert/touch your key**
4. **Signed in**: you return to the page that asked for the sign-in

The username is required (`POST /api/v2/auth/login/webauthn/start` answers 400 without one). The sign-in page remembers the method last used and offers the key first next time.

### Fallback to Password

If the key is not available, type the password in the same form: the sign-in page asks for the username and password at once.

### Unlocking a locked session

At the end of the inactivity timeout, or when you lock it, the screen locks instead of signing out. The lock screen offers **Unlock with a passkey** (a key of this account) next to the password and the client certificate; no other sign-in reopens a locked session.

---

## Managing Credentials

### View Credentials

My Account → Security → Security Keys (WebAuthn/FIDO2) shows:
- Credential name (your label)
- Added date
- Last used date

### Remove Credential

1. Click the trash icon (**Delete**) next to the credential
2. Confirm deletion
3. Credential immediately revoked

**⚠️ Warning:** Removing all credentials requires password login!

### Lost keys

A lost key still signs in without a password until it is disabled or removed. In a user's details (**Users**, section **Security keys**), an administrator sees that user's security keys and can disable, enable or remove one (`write:users`). Removing or disabling the last second factor of an account whose 2FA is required asks for a second confirmation; the user then enrols a factor again at the next login, as after a 2FA reset. Each change is recorded in the audit log (`webauthn_admin_delete`, `webauthn_admin_disable`, `webauthn_admin_enable`) with the administrator, the account and the key.

### Multiple Credentials

Register multiple keys:
- Primary key (daily use)
- Backup key (stored securely)
- Biometric (convenience)
- Platform authenticator (device-specific)

---

## Supported Browsers

### Full Support
- **Chrome/Edge**: 67+ (Windows, macOS, Linux, Android)
- **Firefox**: 60+ (Windows, macOS, Linux)
- **Safari**: 13+ (macOS, iOS)
- **Opera**: 54+

### Platform-Specific

| Platform | USB Keys | Biometric | Platform Auth |
|----------|----------|-----------|---------------|
| Windows 10+ | ✅ | ✅ (Hello) | ✅ |
| macOS | ✅ | ✅ (Touch ID) | ✅ |
| Linux | ✅ | ⚠️ (limited) | ⚠️ |
| iOS 14+ | ⚠️ (NFC) | ✅ (Face/Touch ID) | ✅ |
| Android 7+ | ✅ (USB-C/NFC) | ✅ | ✅ |

---

## Security Keys

### YubiKey

**Models Supported:**
- YubiKey 5 Series (USB-A, USB-C, NFC)
- YubiKey 5C Nano
- YubiKey 5 NFC
- Security Key by Yubico

**Setup:**
1. Insert YubiKey
2. Register in UCM
3. Touch gold sensor when prompted

### Google Titan

**Models Supported:**
- Titan Security Key (USB-A/NFC)
- Titan Security Key USB-C

**Setup:**
Similar to YubiKey - insert and touch.

### SoloKey

Open-source FIDO2 key:
- Solo v2
- SoloPRO

### Windows Hello

Built-in biometric or PIN:
1. Setup Windows Hello in Windows Settings
2. Register in UCM
3. Use face/fingerprint/PIN to login

### Touch ID / Face ID

macOS/iOS biometric:
- MacBook with Touch Bar
- iPhone/iPad with Face ID or Touch ID
- Credential stored in device Secure Enclave

---

## Troubleshooting

### Registration Fails

**Check:**
1. **Browser support**
   ```
   - Update to latest browser version
   - Try Chrome/Firefox if Safari fails
   ```

2. **HTTPS required**
   ```
   - WebAuthn only works over HTTPS
   - Localhost exempt for testing
   ```

3. **Key compatibility**
   ```
   - Use FIDO2-certified key
   - Update key firmware if available
   ```

### Login Fails

**"No credentials found"**
```
- Wrong username entered
- Credential not registered for this user, or disabled
```

**"Credential not recognized"**
```
- Key registered on different account
- Credential revoked
- Try password login
```

**Timeout**
```
- Insert key within 60 seconds
- Check USB connection
- Try different USB port
```

### Browser Issues

**Chrome:** "Allow this site to see your security key"
```
- Click "Allow" in permission prompt
- Check browser flags: chrome://flags/#enable-webauthn
```

**Firefox:** Permission denied
```
- about:config
- Set security.webauthn.enable = true
```

**Safari:** No prompt appears
```
- Check System Preferences → Security
- Ensure Touch ID enabled
```

---

## Security Best Practices

### Do

- **Register backup key** - Store securely offsite
- **Use PIN protection** - If key supports it
- **Name credentials clearly** - Know which is which
- **Revoke lost keys immediately**
- **Use biometric** - For convenience

### Don't

- **Share security keys** - Each user should have own
- **Leave key inserted** - Remove after use
- **Forget backup** - Have alternative login method
- **Trust public computers** - Use only on trusted devices

---

## Advanced Configuration

### Enforce Two-Factor Authentication

Administrators can require a second factor via **Settings → Security → Enforce Two-Factor Authentication** (`enforce_2fa`, for local accounts; SSO providers have their own **Enforce 2FA** toggle). A user who logs in with a password and has no second factor must enroll one before getting a session: TOTP, or a security key (**Or register a security key instead**). Logging in with WebAuthn or mTLS satisfies it, and an admin can exempt individual users. Under enforcement TOTP can be turned off while a key remains.

### User Verification

Passwordless sign-in and unlocking a locked session require user verification (PIN or biometric): a key that cannot verify its user does not sign in alone. Registration and the second factor after a password ask for it as `preferred`. This behavior is fixed and not configurable.

---

## API Endpoints

### Registration
```
POST /api/v2/webauthn/register/options     # Get registration options (challenge)
POST /api/v2/webauthn/register/verify      # Verify and store credential
```

### Authentication
```
POST /api/v2/auth/login/webauthn/start     # Get authentication challenge
POST /api/v2/auth/login/webauthn/verify    # Verify assertion and login
```

### Second factor
```
POST /api/v2/auth/login/2fa/webauthn/options   # Challenge for the pending password login
POST /api/v2/auth/login/2fa/webauthn/verify    # One attempt per challenge
PUT  /api/v2/account/2fa/webauthn              # {"enabled": true} or {"enabled": false, "password": "..."}
```

### Unlock

```
POST /api/v2/auth/unlock/webauthn/options      # Challenge for the locked session's own account
POST /api/v2/auth/unlock/webauthn/verify
```

Audited and rate-limited as the sign-in.

When the password login answers `"requires_2fa": true`, its `methods` list says which second factors the account has: `totp` and/or `webauthn`. `GET /api/v2/account/profile` reports `webauthn_2fa`, `two_factor_enforced` and `two_factor_methods`.

### Credential Management
```
GET    /api/v2/webauthn/credentials                    # List user credentials
DELETE /api/v2/webauthn/credentials/<credential_id>    # Remove credential
POST   /api/v2/webauthn/credentials/<credential_id>/toggle  # Enable/disable credential
```

These routes reach only the caller's own keys. Another user's keys (`write:users`):
```
GET    /api/v2/users/<user_id>/webauthn                     # List the user's keys
PATCH  /api/v2/users/<user_id>/webauthn/<credential_id>     # {"enabled": false}
DELETE /api/v2/users/<user_id>/webauthn/<credential_id>
```
Removing or disabling the last second factor of an account whose 2FA is required answers `409` (`reason: last_second_factor`); repeat with `?confirm=last_factor` to go ahead.

### Implementation Details

- Backend: `webauthn_service.py` with FIDO2 server-side verification
- Passkey support: `residentKey: 'preferred'` (discoverable credentials when the authenticator supports them; non-discoverable credentials also accepted)
- Credentials stored in `webauthn_credentials` table
- See [API Reference](API-Reference) for full request/response details

---

## Related Documentation

- [User Management](User-Management) - Admin user configuration
- [Security](Security) - Best practices
- [Troubleshooting](Troubleshooting) - Common issues

---

## Standards Compliance

- ✅ **W3C WebAuthn Level 2**
- ✅ **FIDO2** (CTAP2)
- ✅ **FIDO U2F** (legacy, for compatibility)

---

**Need Help?** See [Troubleshooting](Troubleshooting) or [GitHub Issues](https://github.com/NeySlim/ultimate-ca-manager/issues)
