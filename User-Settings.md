# User Settings

**Version:** 3.12

## My Account

Personal settings of the signed-in user, on the **My Account** page (`/account`), opened from the account menu (your initials at the right of the top bar) or through the search. Profile, security and API keys are on one page, each in its frame; the table of contents on the left jumps to them (on a phone, the *Go to section* list). A link to `/account?tab=security` or `/account?tab=api-keys` opens the page on that frame.

![My Account](https://raw.githubusercontent.com/NeySlim/ultimate-ca-manager/main/docs/screenshots/account.png)

## Profile

- **Account Information**: username, **Full Name**, **Email** and role
- The name and email are edited in place: the save bar at the bottom says what is changed and not saved, **Undo changes** puts back the stored values and **Save** sends them (Enter in a field too). A change not yet saved is marked *Modified* in the table of contents and kept in this tab when you leave the page
- **Preferences**: the **Interface language**, saved with your account, and **Close the inspector when navigating** (off by default: the objects open in the inspector stay open across pages; kept in this browser)
- **Account Activity**: creation date, last login, total logins and status

The theme (one of seven families: Atelier, Aurore, Sunset, Métal, Verre, Encre, Phosphore) and its mode (System, Dark or Light) are chosen from the theme button of the top bar, and by administrators under **Settings → Appearance & Language**, which also holds the instance theme (used by every account that has not chosen its own and by the sign-in page). An Orange Sunset choice kept from 2.x opens in Sunset. The language is also chosen from the globe button of the top bar. Language, theme and mode are saved with your account and follow you across browsers (`GET`/`PUT /api/v2/account/preferences`). See [Themes](Themes).

## Security

### Change Password
- **Current Password**, **New password** (min 8 characters by default, configurable), **Confirm New Password**
- Your other sessions are signed out; the one you changed it from stays, under a new identifier. An administrator's password reset or 2FA reset signs out every session of the account
- Failed checks of the current password count per account: past `max_login_attempts` the change answers `429` until the lockout duration has passed
- An account created by an SSO provider gets no password reset link by e-mail

### Two-Factor Authentication
- **Authenticator App (TOTP)**: **Enable 2FA**, scan the QR code with an authenticator app, or copy the key shown under it into an app that cannot scan (3.12, [#517](https://github.com/NeySlim/ultimate-ca-manager/issues/517)), enter the 6-digit code and **Verify & Enable**. The recovery codes are then shown until you tick *I've saved my backup codes*
- **Backup codes** (3.12, [#518](https://github.com/NeySlim/ultimate-ca-manager/issues/518)): eight codes that each work once, to sign in, unlock the session or disable 2FA without the app. At the second step of a sign-in or an unlock choose **Use a backup code**; case, spaces and dashes do not matter. Before 3.12 these screens refused them. The **Backup codes** row says how many are left (**Codes left**)
- **Regenerate**, on that row, creates eight new codes against a code from your authenticator app (a backup code is not accepted there); the former ones stop working
- **Disable 2FA** asks for a code from the app, or a backup code (3.12)
- Each code is accepted once: a code already used, at a login or to disable 2FA, is refused within its 30-second step (RFC 6238)
- **Security key as second factor**: once a key is registered, have every password login ask for one of your keys; turning it off asks for your password. Under enforced 2FA without TOTP it cannot be turned off
- **Active second factors** lists the factors a password login asks for
- Confirming or disabling TOTP, regenerating recovery codes, and changing your security keys or the key as second factor sign out your other sessions, as a password change does

### Security Keys (WebAuthn/FIDO2)
- **Register Security Key** (YubiKey, Touch ID, Windows Hello)
- Manage registered keys; remove old ones (not the last one while it is your only required second factor)

See [WebAuthn-Support](WebAuthn-Support) for details.

### Client Certificates (mTLS)
- **Add Certificate**, then a source: **Generate** (from a CA), **Import** (a PEM file, or a binary `.cer` or `.crt`) or **Assign Existing** (one of your certificates already in UCM)
- View your certificates: one past its end shows *Expired*, in red
- Download or remove a certificate

See [MTLS-Authentication](MTLS-Authentication) for details.

## API Keys
- **Create API Key**: a name, a **Permission Scope** (Full Access, Read & Write, Read Only, Certificates Only, never more than your own permissions) and **Expires In (days)** (empty or 0 for a key that never expires)
- The full key is shown once, at creation: copy it then
- A key is sent as `X-API-Key`, or `Authorization: Bearer ucm_ak_...`
- View and revoke your keys
- A key created with another API key expires no later than that key; regenerating (API only) keeps the key's lifetime and refuses (409) a revoked or expired key
- API keys cannot change your profile, password, second factors, security keys, mTLS certificates or sessions: sign in interactively

## Session

- The account menu shows your session as the server knows it: sign-in method (with the SSO or LDAP provider), second factors, inactivity lock and end of the session
- **Lock** in the account menu, or Alt+Shift+L (Option+Shift+L on a Mac) outside a text field, locks the session at once in every tab; at the end of the inactivity timeout the screen locks instead of signing out. The lock screen offers your password (then your second factor, or a backup code since 3.12), your client certificate or your passkey
- Five minutes before the inactivity timeout a banner shows the time left; **Extend** keeps the session. Only key presses, clicks, scrolls and touches count as activity

The page lists no sessions. `POST /api/v2/account/sessions/revoke-all` signs out the account's other sessions; the session it is sent from stays, under a new identifier. The list (`GET /api/v2/account/sessions`) and single-session revocation answer, but no session is recorded there, so the list is empty.
