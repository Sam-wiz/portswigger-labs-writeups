# Title: Unprotected Admin Functionality

# **Description**

The application exposes an administrative panel at a non-default URL path but fails to enforce any server-side access control on it. The path is disclosed in the site's `robots.txt` file under a `Disallow` directive — a file intended to instruct web crawlers not to index the path, which paradoxically advertises its existence to any human who looks.

The core failure is **security through obscurity**: the application assumes that because the admin path is not linked from the UI, it will not be found. No authentication check, role check, or IP restriction is enforced on the endpoint itself. Any unauthenticated user who navigates to the URL is granted full admin functionality.

`robots.txt` is publicly readable by design and is one of the first files reconnaissance tools and attackers check.

# **Steps to Exploit**

1. Navigate to `https://YOUR-LAB-ID.web-security-academy.net/robots.txt`.
2. Read the `Disallow` entry — it reveals the admin panel path (e.g., `/administrator-panel`).
3. Navigate directly to `https://YOUR-LAB-ID.web-security-academy.net/administrator-panel` in the browser.
4. The admin interface loads without any login prompt or access check.
5. Use the exposed interface to delete the user `carlos`.

# **Proof of Concept**

**`robots.txt` contents:**

```
User-agent: *
Disallow: /administrator-panel
```

**Direct access request (no authentication):**

```
GET /administrator-panel HTTP/2
Host: YOUR-LAB-ID.web-security-academy.net
```

**Response: HTTP 200 OK** — the admin panel renders fully without any credential check.

**Admin delete action:**

```
GET /administrator-panel/delete?username=carlos HTTP/2
```

**Screenshot – `/robots.txt` in browser exposing the admin panel path:**

![robots.txt showing admin path](<images/Unprotected admin functionality.png>)

# **Impact**

- Complete access to all administrative functionality (user management, data access, configuration) without any credential.
- Arbitrary user deletion, privilege escalation, and data manipulation available to any internet user.
- `robots.txt` exposure means the path is indexed in attacker tooling and reachable with zero reconnaissance effort.
- Breach of the application's entire user base — admin access typically reaches all customer data.
- If combined with an XSS or CSRF on the admin panel, full automated exploitation is trivial.

# **Mitigation / Remediation**

1. Enforce **server-side access control** on every admin endpoint. Check that the requesting session belongs to a user with the `admin` role before serving any response — regardless of what URL they used to reach it.
2. Remove the admin path from `robots.txt`. Never use `robots.txt` as a security boundary — it is public by design.
3. Restrict the admin panel to a separate subdomain or internal network segment not reachable from the public internet.
4. Implement an allowlist of admin IP addresses or require VPN/bastion access for administrative functions.
5. Log and alert on all requests to admin paths from non-admin sessions.

# **CVSS Score**

CVSS v3.1 Score: **9.8 (Critical)**
Vector: `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`

# **CVSS Justification**

| Metric | Value | Reasoning |
|---|---|---|
| Attack Vector | Network | Reachable from any internet-connected browser |
| Attack Complexity | Low | Requires only reading `robots.txt` and navigating to the disclosed URL |
| Privileges Required | None | No login or credentials of any kind are required |
| User Interaction | None | Entirely attacker-driven; no victim action needed |
| Scope | Unchanged | Impact contained within the application |
| Confidentiality | High | Full access to all user data via the admin panel |
| Integrity | High | Arbitrary user deletion and data modification possible |
| Availability | High | Admin can delete users, content, or disable the application |
