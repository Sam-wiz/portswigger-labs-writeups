# Title: Exploiting an API Endpoint Using Documentation

# **Description**

The application exposes its API documentation (Swagger / OpenAPI spec) at a publicly accessible path (`/api`). The documentation is intended for internal developer use but has been left unprotected on the production server.

API documentation acts as a precise attack map: it enumerates all endpoints, describes their parameters, and specifies available HTTP methods — including destructive ones like `DELETE`. An attacker who discovers the documentation gains a complete understanding of the API surface without any manual reverse-engineering.

In this lab, the Swagger UI at `/api` reveals a `DELETE /api/user/{username}` endpoint. Because the endpoint itself also lacks proper authorization checks, any authenticated user (or even an unauthenticated user depending on the API design) can invoke it to delete arbitrary accounts.

# **Steps to Exploit**

1. Browse the application and discover the API base path (e.g., by observing API calls in Burp's HTTP history to `/api/...`).
2. Navigate to `/api` in the browser. The Swagger / OpenAPI documentation UI renders, listing all available endpoints.
3. Locate the `DELETE /api/user/{username}` endpoint in the documentation.
4. Intercept any existing API request in Burp and send it to Repeater. Change the HTTP method to `DELETE` and the path to `/api/user/carlos`.
5. Send the request. The server returns **204 No Content** confirming the user was deleted.

# **Proof of Concept**

**Discovery — API documentation at `/api`:**

```
GET /api HTTP/2
Host: YOUR-LAB-ID.web-security-academy.net
```

Response: Swagger UI listing endpoints including `DELETE /api/user/{username}`.

**Exploitation request:**

```
DELETE /api/user/carlos HTTP/2
Host: YOUR-LAB-ID.web-security-academy.net
Cookie: session=YOUR_SESSION_COOKIE
```

**Server response:**

```
HTTP/2 204 No Content
```

The `204 No Content` confirms the resource was deleted successfully.

**Screenshot – Burp Repeater showing the `DELETE /api/user/carlos` request returning 204 No Content:**

![DELETE request returning 204](<images/Exploiting an API endpoint using documentation.png>)

# **Impact**

- Exposed API documentation reveals the complete attack surface to any visitor.
- Unauthenticated or low-privilege users can invoke destructive endpoints not intended for their access level.
- Arbitrary account deletion, data exfiltration, or resource manipulation depending on the documented endpoints.
- Documentation may also expose internal hostnames, authentication schemes, and data models.
- In production environments, similar exposure has led to mass user data deletion and account takeover.

# **Mitigation / Remediation**

1. **Restrict access to API documentation** — serve it only on internal networks, behind authentication, or remove it from production entirely.
2. Enforce **authorization checks on every API endpoint** server-side. The `DELETE /api/user/{username}` endpoint must verify the requesting user has admin privileges before executing.
3. Use API gateway policies to enforce method-level authorization (e.g., only `admin` role can call `DELETE` on `/api/user/*`).
4. Conduct regular API inventory audits to identify and retire undocumented or forgotten endpoints.
5. Implement rate limiting and anomaly detection on destructive HTTP methods (`DELETE`, `PUT`, `PATCH`) to detect abuse.

# **CVSS Score**

CVSS v3.1 Score: **7.5 (High)**
Vector: `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N`

# **CVSS Justification**

| Metric | Value | Reasoning |
|---|---|---|
| Attack Vector | Network | Documentation and endpoint accessible via standard HTTP |
| Attack Complexity | Low | Documentation provides the exact endpoint and method; no guessing required |
| Privileges Required | None | API documentation is publicly readable; deletion endpoint lacks auth check |
| User Interaction | None | Entirely attacker-driven |
| Scope | Unchanged | Impact confined to the application's user database |
| Confidentiality | None | No data exfiltrated in this specific attack path |
| Integrity | High | Arbitrary user accounts can be permanently deleted |
| Availability | None | No service disruption beyond the deleted account |
