# Title: JWT Authentication Bypass via `jwk` Header Injection

# **Description**

JSON Web Tokens (JWTs) are signed using a key that the server holds privately. The `alg` header tells the server which algorithm to use for verification, and the optional `jwk` header parameter is defined in RFC 7517 to allow a public key to be embedded directly inside the token header.

A vulnerability arises when the server trusts the key presented in the `jwk` header without validating it against a pre-configured whitelist of trusted keys. An attacker can generate their own RSA key pair, embed the public key inside the token's `jwk` parameter, modify the payload (e.g., escalating the `sub` claim to `administrator`), and sign the token with their own private key. The server extracts the embedded public key to verify the signature — which passes — and grants access as the impersonated user.

The flawed verification logic reduces to:

```
verify(token.signature, key=token.header.jwk)  ← attacker controls both
```

instead of the correct:

```
verify(token.signature, key=trusted_key_store.lookup(token.header.kid))
```

# **Steps to Exploit**

1. Intercept a request to an authenticated endpoint (e.g., `/my-account`) using Burp Suite and send it to Repeater.
2. Navigate to the **JWT Editor** tab in Burp and generate a new RSA key pair.
3. Modify the `sub` claim in the JWT payload from `wiener` to `administrator`.
4. Execute an **Embedded JWK** attack via the JWT Editor. This rewrites the token header to include the newly generated public key inside the `jwk` parameter and signs the token with your private key.
5. Send the modified request. The server blindly trusts the `jwk` header key instead of verifying it against a whitelist, accepts the self-signed token, and returns the administrator response.

# **Proof of Concept**

**Original Header:**

```json
{
  "kid": "...",
  "alg": "RS256"
}
```

**Modified Header with Injected JWK:**

```json
{
  "kid": "8df83827-0243-41bb-b6d8-21d491f09516",
  "alg": "RS256",
  "jwk": {
    "kty": "RSA",
    "e": "AQAB",
    "kid": "8df83827-0243-41bb-b6d8-21d491f09516",
    "n": "v3..."
  }
}
```

**Modified Payload:**

```json
{
  "sub": "administrator",
  "iat": 1700000000,
  "exp": 1700003600
}
```

**Screenshot 1:** Modified JWT in Burp Repeater showing the injected `jwk` parameter in the header.

![Screenshot 1 – Injected JWK header in Burp Repeater](images/JWT-4.png)

**Screenshot 2:** HTTP 200 OK response confirming access to the Administrator panel.

![Screenshot 2 – Admin panel access](images/JWT-4.1.png)

# **Impact**

- Complete authentication bypass — any user session can be forged.
- Privilege escalation to administrator without valid credentials.
- Full access to sensitive endpoints, user data, and admin functionality.
- An attacker with no initial privileges can take over the entire application.
- Invalidates all assumptions made by the access control model.

# **Mitigation / Remediation**

1. Never trust cryptographic material supplied by the client. The server must resolve the signing key exclusively from an internal, pre-configured trusted key store.
2. Explicitly reject JWTs that contain a `jwk`, `jku`, or `x5u` header parameter unless the embedded value matches a strictly maintained server-side whitelist.
3. Use a mature, well-audited JWT library that enforces key pinning by default.
4. Rotate signing keys periodically and revoke compromised tokens immediately.
5. Audit all JWT verification paths to ensure they do not fall through to a "use key from token" code branch.

# **CVSS Score**

CVSS v3.1 Score: **9.1 (Critical)**
Vector: `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:N`

# **CVSS Justification**

| Metric | Value | Reasoning |
|---|---|---|
| Attack Vector | Network | Exploitable remotely via a crafted HTTP request |
| Attack Complexity | Low | No special race condition or precondition required |
| Privileges Required | None | Attacker only needs a valid low-privilege session token to tamper with |
| User Interaction | None | No victim action required |
| Scope | Changed | Authentication bypass crosses into the authorization system scope |
| Confidentiality | High | Full access to administrator data and all user records |
| Integrity | High | Attacker can perform any admin action, including modifying data |
| Availability | None | No service disruption observed |
