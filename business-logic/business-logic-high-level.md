# Title: High-Level Logic Vulnerability

# **Description**

The application fails to validate that quantity values submitted to the cart must be positive integers. The add-to-cart endpoint accepts negative quantities and applies them to the cart's running total — effectively subtracting the item's price from the cart rather than adding it.

This creates a negative-balance exploit: by adding an expensive item with a negative quantity, an attacker drives the cart total into a large negative number. The checkout system does not validate that the final total is greater than zero before processing the order. By then adding a small number of cheaper items to bring the total to a small positive number that falls within the attacker's budget, the attacker successfully checks out and acquires the expensive item at effectively no cost.

The flaw is not in the arithmetic — the math is correct. The flaw is in the absence of a **business rule constraint**: the application never checks that quantities and totals are within sensible, positive bounds before completing a financial transaction.

# **Steps to Exploit**

1. Add the Leather Jacket (`productId=1`) to your cart with `quantity=1`. Intercept this request.
2. Send the request to Repeater. Change `quantity=1` to `quantity=-1`. Forward it. Note that the cart now shows a **negative** subtotal for the Leather Jacket.
3. Continue adjusting quantities and adding cheap items until the cart total is a small positive number within your available balance (e.g., between $0.01 and your store credit).
4. Proceed to checkout. The server processes the order and accepts a near-zero total, effectively giving you the Leather Jacket for free.

# **Proof of Concept**

**Step 1 — Add Leather Jacket with negative quantity:**

```
POST /cart HTTP/2
Content-Type: application/x-www-form-urlencoded

productId=1&quantity=-1&redir=PRODUCT
```

**Cart state after injection:**

```
Leather Jacket   ×(-1)   -$1,337.00
─────────────────────────────────────
Subtotal:               -$1,337.00
```

**Step 2 — Add cheap item to bring total to positive:**

```
POST /cart HTTP/2

productId=2&quantity=1&redir=PRODUCT   ← cheap item, e.g., $10.00
```

**Cart state (adjusted to exploit balance):**

```
Leather Jacket   ×(-1)   -$1,337.00
Cheap Item       ×134       $1,340.00
─────────────────────────────────────
Total:                        $3.00   ← within available credit
```

Checkout completes. The Leather Jacket is included in the order despite the manipulated quantity.

**Screenshot – Cart page displaying a negative subtotal after the injected negative quantity:**

![Cart showing negative total](<images/High-level logic vulnerability.png>)

# **Impact**

- High-value items can be acquired at near-zero cost by exploiting arithmetic without any validation.
- No technical depth required — the attack uses the application's own cart math against itself.
- Negative quantities can be applied to any item, allowing flexible manipulation of cart totals.
- Financial loss scales with the price differential between the exploited expensive item and the cheap balancing items.
- Demonstrates that quantity constraints enforced only on the client side (e.g., HTML `min="1"`) are trivially bypassed via Burp.

# **Mitigation / Remediation**

1. **Enforce server-side quantity validation**: reject any quantity value that is not a positive integer greater than zero before adding it to the cart.
2. **Validate the cart total before checkout**: ensure the order total is strictly greater than zero (or the minimum required amount) as an absolute check, regardless of how the line items were constructed.
3. Set a minimum quantity floor of `1` at the database/ORM layer so that negative or zero quantities cannot be persisted.
4. Recompute the final order total server-side at the moment of payment confirmation — do not trust the stored cart total from an earlier session state.
5. Implement order anomaly detection: flag and hold orders where any line item has a negative quantity or where the total is below a reasonable threshold.

# **CVSS Score**

CVSS v3.1 Score: **6.5 (Medium)**
Vector: `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:N`

# **CVSS Justification**

| Metric | Value | Reasoning |
|---|---|---|
| Attack Vector | Network | Exploitable via a standard HTTP POST from any location |
| Attack Complexity | Low | Single integer sign flip; no encoding or special tools needed beyond a proxy |
| Privileges Required | Low | Requires a registered account to add items to the cart |
| User Interaction | None | Entirely attacker-driven |
| Scope | Unchanged | Impact confined to the application's cart and order system |
| Confidentiality | None | No data exfiltrated |
| Integrity | High | Financial records manipulated — orders placed at fraudulent totals |
| Availability | None | No service disruption |
