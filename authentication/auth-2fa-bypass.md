# Title: 2FA Simple Bypass

# **Description**

The application implements two-factor authentication by redirecting users to `/login2` after a successful first-factor login. However, it fails to enforce that the second factor has been completed before granting access to authenticated endpoints.

The session cookie is issued after the **first factor** (password) is validated. The second-factor page (`/login2`) is simply a UI prompt — it does not gate the session's privilege level. Any request made with the session cookie to an authenticated endpoint (e.g., `/my-account`) is accepted by the server as fully authenticated, regardless of whether the user completed the OTP step.

The flaw is an **authentication state machine bypass**: the server tracks that the first factor passed (by issuing a session) but never records that the second factor was also required and not yet completed. Skipping the second factor page entirely is sufficient to access protected resources.

```
POST /login   → credentials valid → session cookie issued
GET  /login2  → [SKIP THIS STEP]
GET  /my-account  → session cookie valid → access granted  ← 2FA was never verified
```

# **Steps to Exploit**

1. Log in with the victim's credentials (`carlos:montoya` as provided in the lab). The server redirects to `/login2` for the OTP prompt.
2. Instead of entering the OTP, **manually navigate** to `/my-account` in the browser URL bar.
3. The server grants access to Carlos's account page — confirming that the session cookie alone (issued at first-factor) is sufficient to access authenticated endpoints.

Repeat for any account whose first-factor credentials are known.

# **Proof of Concept**

**Normal authentication flow:**

```
1. POST /login         → { username=carlos, password=montoya }  → 302 → /login2
2. POST /login2        → { mfa-code=XXXXXX }                    → 302 → /my-account
```

**Bypassed flow:**

```
1. POST /login         → { username=carlos, password=montoya }  → 302 → /login2
2. GET  /my-account    → [cookie: session=ISSUED_AFTER_STEP_1]  → 200 → Account page
```

The session cookie from step 1 is accepted as fully authenticated in step 2 because the server never validates whether `/login2` was completed.

**Screenshot – `/my-account` page rendered as Carlos after skipping the OTP step:**

![Carlos account page rendered](<images/2FA simple bypass.png>)

# **Impact**

- Second-factor authentication is completely negated — any attacker with first-factor credentials bypasses 2FA with no code needed.
- Eliminates the security benefit of 2FA entirely for this application.
- Combined with credential stuffing or phishing for the first factor, this results in full account takeover.
- Users who believe 2FA protects their accounts are given a false sense of security.
- Affects all users on the platform — anyone with a known password has no additional protection.

# **Mitigation / Remediation**

1. Track authentication state in the session explicitly. After first-factor success, mark the session as `mfa_pending=true`. Only clear this flag after successful OTP verification.
2. Any request to an authenticated endpoint while `mfa_pending=true` must be redirected back to `/login2` — not served.
3. Issue a **temporary, restricted session token** after first-factor login that is only valid for the `/login2` endpoint. Replace it with a full session token only after MFA completion.
4. Implement server-side enforcement at the middleware/routing layer — every protected route must verify the full auth state, not just the presence of a session cookie.
5. Set short expiry on the first-factor session so it cannot be reused if the attacker abandons the MFA step.

# **CVSS Score**

CVSS v3.1 Score: **8.1 (High)**
Vector: `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N`

# **CVSS Justification**

| Metric | Value | Reasoning |
|---|---|---|
| Attack Vector | Network | Exploitable remotely by any client that can send HTTP requests |
| Attack Complexity | Low | Simply change the URL after first-factor login; no technical skill required |
| Privileges Required | Low | Requires knowledge of the target's first-factor credentials |
| User Interaction | None | Attacker performs all steps; victim not involved during the bypass |
| Scope | Unchanged | Impact limited to the victim's account on this application |
| Confidentiality | High | Full access to the victim's account data and private information |
| Integrity | High | Attacker can perform any action the victim can (email change, orders, etc.) |
| Availability | None | No disruption to the service |
