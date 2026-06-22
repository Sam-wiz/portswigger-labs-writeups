# Title: Excessive Trust in Client-Side Controls

# **Description**

The application's add-to-cart POST request includes a `price` parameter in the request body — a value that the client (browser) sends to tell the server how much the product costs. The server uses this client-supplied price directly when computing the cart total, without cross-referencing the actual product price stored in its own database.

This is a fundamental business logic failure: **price is not an input the client should control**. The server already knows what every product costs. Accepting a price from the client and using it verbatim is equivalent to letting customers write their own price tags.

The attack requires no injection, no encoding tricks, and no security bypass — it is a straightforward parameter tamper on a field the server should never have accepted from the client.

# **Steps to Exploit**

1. Add the Leather Jacket to your cart and intercept the POST request to `/cart` in Burp Suite.
2. Send the request to Repeater and locate the `price` parameter in the POST body.
3. Change the `price` value from its original amount (e.g., `133700` for $1,337.00) to `1` (i.e., $0.01).
4. Forward the modified request.
5. Navigate to the cart — the Leather Jacket is now listed at $0.01.
6. Proceed to checkout and complete the purchase at the manipulated price.

# **Proof of Concept**

**Original POST body (add to cart):**

```
productId=1&redir=PRODUCT&quantity=1&price=133700
```

**Tampered POST body:**

```
productId=1&redir=PRODUCT&quantity=1&price=1
```

**Cart total after tampering:**

```
Leather Jacket   ×1   $0.01
─────────────────────────────
Total:                $0.01
```

**Server response:** `302 Found → /cart` — item added at the manipulated price without error.

**Screenshot – Order confirmation page showing the Leather Jacket purchased at the manipulated price:**

![Order confirmed at manipulated price](<images/Excessive trust in client-side controls.png>)

# **Impact**

- Any product on the platform can be purchased for an arbitrary price, including $0.01.
- Direct financial loss — the merchant fulfils orders but receives no revenue.
- No technical sophistication required; any user with a browser proxy can perform this attack.
- Scalable: an attacker can purchase unlimited high-value items at near-zero cost.
- Demonstrates that client-side price enforcement (JavaScript validation, hidden fields) provides zero security.

# **Mitigation / Remediation**

1. **Never accept price from the client.** The server must look up the product's price from its own database using the `productId` and use that value — the client should not send a price parameter at all.
2. Remove the `price` parameter from the add-to-cart API entirely. If a price must be confirmed, have the server return the price at checkout and verify it matches the database record at the moment of payment.
3. Recompute the cart total server-side on every checkout request by multiplying `quantity × db_price` — never trust the stored cart total if it could have been client-influenced.
4. Implement anomaly detection that alerts when an order's total is significantly below the expected price range for the item.
5. Conduct a business logic review of all transactional endpoints to identify other client-supplied financial parameters.

# **CVSS Score**

CVSS v3.1 Score: **6.5 (Medium)**
Vector: `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:N`

# **CVSS Justification**

| Metric | Value | Reasoning |
|---|---|---|
| Attack Vector | Network | Exploitable via a standard HTTP POST from any location |
| Attack Complexity | Low | Single parameter value change; no encoding or chaining required |
| Privileges Required | Low | Requires a registered account to add items to cart |
| User Interaction | None | Entirely attacker-driven |
| Scope | Unchanged | Impact confined to the application's order and payment system |
| Confidentiality | None | No data is read or exfiltrated |
| Integrity | High | Financial records are manipulated — orders placed at fraudulent prices |
| Availability | None | No service disruption |
