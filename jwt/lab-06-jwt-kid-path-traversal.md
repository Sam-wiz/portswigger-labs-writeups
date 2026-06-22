# Title: JWT Authentication Bypass via `kid` Header Path Traversal

# **Description**

The `kid` (Key ID) header parameter in a JWT is used by the server to look up which key should be used to verify the token's signature. When the server uses the `kid` value to construct a file path and reads the key material from disk without sanitizing the input, an attacker can perform a **path traversal** to redirect the key lookup to an arbitrary file on the filesystem.

`/dev/null` on Linux is a special file that always reads as empty (zero bytes), which corresponds to an empty string `""` as a secret key. By setting the `kid` to `../../../../../../../dev/null` and signing the JWT with an empty string as the HMAC secret, the attacker produces a signature that the server can independently verify — because both sides derive the same empty-string key from the same `/dev/null` file.

The flawed server-side lookup:

```
key = read_file("/keys/" + token.header.kid)   ← no path sanitization
verify_hmac(token, key)
```

Becomes:

```
key = read_file("/dev/null")  → ""
verify_hmac(token, "")        ← passes, attacker signed with "" too
```

# **Steps to Exploit**

1. In the Burp **JWT Editor**, generate a new **Symmetric Key**. Edit the key JSON and set the `k` value to `AA==` (the Base64 encoding of a null byte / empty string).
2. Intercept an authenticated request and send it to Repeater.
3. Modify the `sub` claim in the JWT payload to `administrator`.
4. Modify the `kid` header to: `../../../../../../../dev/null`.
5. Sign the modified JWT using the empty Symmetric Key created in step 1.
6. Send the request. The server resolves the `kid` path traversal to `/dev/null`, reads an empty key, and validates the HMAC — which matches the empty key used to sign the token.

# **Proof of Concept**

**Modified JWT Header:**

```json
{
  "kid": "../../../../../../../dev/null",
  "alg": "HS256"
}
```

**Modified JWT Payload:**

```json
{
  "sub": "administrator",
  "iat": 1700000000,
  "exp": 1700003600
}
```

**Symmetric Key used for signing (Burp JWT Editor):**

```json
{
  "kty": "oct",
  "kid": "attacker-key",
  "k": "AA=="
}
```

The `AA==` value decodes to a single null byte, which functions as an empty HMAC secret — matching the content of `/dev/null`.

**Screenshot 1:** JWT header in Burp Repeater showing the path traversal string in the `kid` field.

![Screenshot 1 – Path traversal kid header](images/JWT-6.png)

**Screenshot 2:** HTTP 200 OK response confirming administrator access.

![Screenshot 2 – Admin panel response](images/JWT-6.1.png)

# **Impact**

- Complete authentication and authorization bypass.
- An unauthenticated or low-privilege attacker can forge a token for any user, including `administrator`.
- Full compromise of application integrity — any action performable by admin is now available to the attacker.
- Exposes the server's filesystem indirectly, confirming that key material is loaded from predictable paths.
- Undermines all session-based access controls.

# **Mitigation / Remediation**

1. Never use the `kid` value to directly construct filesystem paths. Map `kid` values to keys using a hardcoded lookup table or a database — never the OS file layer.
2. If file-based key lookup is unavoidable, canonicalize the path and verify it is confined within the intended key directory before reading.
3. Restrict the JWT library to a fixed algorithm and a fixed key reference; do not allow the client to influence key selection at all.
4. Validate all `kid` header values against an allowlist of known key identifiers before processing.
5. Run the application process with the minimum filesystem permissions necessary (principle of least privilege).

# **CVSS Score**

CVSS v3.1 Score: **9.1 (Critical)**
Vector: `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:N`

# **CVSS Justification**

| Metric | Value | Reasoning |
|---|---|---|
| Attack Vector | Network | Exploitable via a crafted HTTP request with no physical access required |
| Attack Complexity | Low | Path traversal string is trivial; no timing or precondition dependency |
| Privileges Required | None | Only a baseline session cookie is needed; the JWT itself can be completely forged |
| User Interaction | None | No victim action required |
| Scope | Changed | Auth bypass crosses the session/authorization boundary |
| Confidentiality | High | Attacker gains full read access to all data visible to the administrator |
| Integrity | High | Attacker can perform write/delete operations available to administrator |
| Availability | None | No denial-of-service observed |
