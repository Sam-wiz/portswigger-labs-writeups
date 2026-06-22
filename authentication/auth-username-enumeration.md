# Title: Username Enumeration via Different Responses

# **Description**

The application's login endpoint returns subtly different error messages depending on whether the supplied username exists in the database:

- **Invalid username** → returned when no account matches the supplied username.
- **Incorrect password** → returned when the username exists but the password is wrong.

These distinct messages allow an attacker to determine valid usernames with certainty before brute-forcing passwords, dramatically narrowing the attack surface. The difference may appear in the response body text, response length, or HTTP status code — any measurable delta is sufficient.

This is a two-phase attack:
1. **Username enumeration**: Brute-force the username field against a wordlist. Identify the one response that differs (message text or response length).
2. **Password brute-force**: Using the confirmed valid username, brute-force the password field against a second wordlist.

# **Steps to Exploit**

1. Navigate to the login page and submit an invalid username. Observe the response: `"Invalid username"`.
2. Intercept the login POST request in Burp Suite and send it to **Intruder**.
3. Clear all payload markers and set the payload position on the `username` value only. Set the password to any fixed string.
4. Load the provided candidate username wordlist as the payload. Start the attack.
5. When the attack completes, sort results by **Response Length**. One entry will have a different length because the response body says `"Incorrect password"` instead of `"Invalid username"`.
6. Note the valid username. Start a second Intruder attack with the username fixed, setting the payload position on `password`. Load the candidate password wordlist.
7. Sort results by response length or look for a `302` redirect — that is the correct password.

# **Proof of Concept**

**Phase 1 — Username enumeration POST body (Intruder):**

```
username=§candidate§&password=test
```

**Distinguishing response for valid username:**

```
Invalid username or password.     ← all invalid usernames
Incorrect password.               ← this one: username exists
```

**Phase 2 — Password brute-force (Intruder):**

```
username=validuser&password=§candidate§
```

**Successful login response:**

```
HTTP/2 302 Found
Location: /my-account
```

**Screenshot 1 – Intruder results table showing the length anomaly that identifies the valid username:**

![Intruder results with length anomaly](<images/Username enumeration via different responses.png>)

**Screenshot 2 – HTTP response body showing "Incorrect password" confirming the valid username:**

![Response showing Incorrect password message](<images/Username enumeration via different responses-1.png>)

# **Impact**

- Reduces the credential brute-force search space from `usernames × passwords` to just `passwords` for the confirmed user.
- Confirms the existence of specific user accounts — enabling targeted social engineering.
- Combined with a weak or common password, leads to full account takeover.
- Username lists harvested here can be reused in credential stuffing attacks across other services.
- No rate limiting or lockout in this lab means the attack completes without obstruction.

# **Mitigation / Remediation**

1. Return a **uniform error message** for all failed login attempts regardless of whether the username exists: e.g., `"Invalid username or password"`.
2. Ensure the response **body length** and **response time** are also indistinguishable between "user not found" and "wrong password" cases — normalization must be total.
3. Implement **account lockout** or exponential backoff after a threshold of failed attempts per username.
4. Deploy **rate limiting** at the IP level and the account level to throttle brute-force attempts.
5. Implement **CAPTCHA** on the login form after a small number of failures to defeat automated attacks.

# **CVSS Score**

CVSS v3.1 Score: **5.3 (Medium)**
Vector: `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N`

# **CVSS Justification**

| Metric | Value | Reasoning |
|---|---|---|
| Attack Vector | Network | Exploitable remotely via repeated HTTP POST requests |
| Attack Complexity | Low | Simple wordlist attack; no special conditions required |
| Privileges Required | None | Login page is publicly accessible |
| User Interaction | None | Entirely automated; no victim action needed |
| Scope | Unchanged | Impact confined to the login mechanism of this application |
| Confidentiality | Low | Reveals which usernames exist — partial account information |
| Integrity | None | Enumeration alone does not modify data |
| Availability | None | No service disruption; attack is read-only |
