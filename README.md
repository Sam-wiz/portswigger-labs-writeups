# PortSwigger Web Security Academy — Lab Writeups

Security lab writeups covering 12 vulnerability categories from the PortSwigger Web Security Academy. Each writeup follows a structured format: description of the vulnerability mechanics, exploitation steps, proof of concept with screenshots, impact assessment, remediation, and CVSS v3.1 scoring.

---

## Structure

```
lab-writeups/
├── access-control/
├── api-testing/
├── authentication/
├── business-logic/
├── csrf/
├── jwt/
├── os-command-injection/
├── sqli/
├── ssrf/
├── ssti/
├── xss/
└── xxe/
```

Each folder contains the writeup `.md` files and an `images/` subfolder with screenshots.

---

## Labs by Topic

### SQL Injection
| Lab | Difficulty |
|---|---|
| [Visible Error-Based SQL Injection](sqli/visible-error-sqli.md) | Apprentice |
| [Boolean Blind SQL Injection via Conditional Responses](sqli/boolean-blind-sqli.md) | Practitioner |

### Cross-Site Scripting (XSS)
| Lab | Difficulty |
|---|---|
| [Stored XSS into onclick Event with Escaped Quotes and Encoded Angle Brackets](xss/stored-xss-onclick-event.md) | Practitioner |
| [Reflected XSS into HTML Context Bypassing WAF with Custom Tags](xss/reflected-xss-custom-tags.md) | Practitioner |

### JWT
| Lab | Difficulty |
|---|---|
| [JWT Authentication Bypass via jwk Header Injection](jwt/lab-04-jwt-jwk-injection.md) | Practitioner |
| [JWT Authentication Bypass via kid Header Path Traversal](jwt/lab-06-jwt-kid-path-traversal.md) | Practitioner |

### OS Command Injection
| Lab | Difficulty |
|---|---|
| [OS Command Injection, Simple Case](os-command-injection/os-cmdi-simple.md) | Apprentice |
| [Blind OS Command Injection with Time Delays](os-command-injection/os-cmdi-blind-time-delay.md) | Practitioner |

### XML External Entity (XXE)
| Lab | Difficulty |
|---|---|
| [Exploiting XXE Using External Entities to Retrieve Files](xxe/xxe-file-retrieval.md) | Apprentice |
| [Exploiting XXE to Perform SSRF Attacks](xxe/xxe-ssrf.md) | Apprentice |

### Server-Side Template Injection (SSTI)
| Lab | Difficulty |
|---|---|
| [Basic Server-Side Template Injection](ssti/ssti-basic.md) | Practitioner |
| [Basic Server-Side Template Injection (Code Context)](ssti/ssti-code-context.md) | Practitioner |

### Cross-Site Request Forgery (CSRF)
| Lab | Difficulty |
|---|---|
| [CSRF Vulnerability with No Defenses](csrf/csrf-no-defenses.md) | Apprentice |
| [CSRF Where Token Validation Depends on Request Method](csrf/csrf-token-method-bypass.md) | Practitioner |

### Authentication
| Lab | Difficulty |
|---|---|
| [Username Enumeration via Different Responses](authentication/auth-username-enumeration.md) | Apprentice |
| [2FA Simple Bypass](authentication/auth-2fa-bypass.md) | Apprentice |

### Authorization (Access Control)
| Lab | Difficulty |
|---|---|
| [Unprotected Admin Functionality](access-control/unprotected-admin.md) | Apprentice |
| [User Role Controlled by Request Parameter](access-control/user-role-cookie.md) | Apprentice |

### API Testing
| Lab | Difficulty |
|---|---|
| [Exploiting an API Endpoint Using Documentation](api-testing/api-documentation-exposure.md) | Apprentice |
| [Finding and Exploiting an Unused API Endpoint](api-testing/api-unused-endpoint.md) | Apprentice |

### Business Logic Vulnerabilities
| Lab | Difficulty |
|---|---|
| [Excessive Trust in Client-Side Controls](business-logic/business-logic-client-side-controls.md) | Apprentice |
| [High-Level Logic Vulnerability](business-logic/business-logic-high-level.md) | Apprentice |

### Server-Side Request Forgery (SSRF)
| Lab | Difficulty |
|---|---|
| [Basic SSRF Against the Local Server](ssrf/ssrf-local-server.md) | Apprentice |
| [Basic SSRF Against Another Back-end System](ssrf/ssrf-backend-system.md) | Apprentice |

---

## Writeup Format

Each writeup is structured as follows:

- **Description** — how and why the vulnerability exists, including the flawed code pattern
- **Steps to Exploit** — numbered reproduction steps
- **Proof of Concept** — payloads, modified queries, and screenshots
- **Impact** — what an attacker can achieve
- **Mitigation / Remediation** — concrete fixes
- **CVSS v3.1 Score** — numeric score, vector string, and per-metric justification
