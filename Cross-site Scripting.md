# Cross-site Scripting - Pending

**What is cross-site scripting (XSS)?**

How Does XSS work?

Cross-site scripting works by manipulating a vulnerable web site so that it returns malicious JavaScript to users. When the malicious code executes inside a victim's browser, the attacker can fully compromise their interaction with the application.

### Fundamentals

- **XSS** = attacker-controlled input reaches victim's browser **as executable JS**, running **in the victim's origin** → breaks same-origin policy from inside.
- Result: attacker acts as victim — read data, perform actions, steal creds, deface, inject trojans.
- **Impact scales with victim:** anonymous → low · bank/email/health → serious · **admin → critical**.
- **XSS vs CSRF:** XSS injects JS; CSRF only forges a request (no JS). **XSS can read CSRF tokens** → tokens don't help if XSS exists.
- **XSS vs SQLi:** XSS = client-side, targets *users* · SQLi = server-side, targets *DB*.

### 3 Types (know cold)

| Type | Payload source | Where it lives | Trigger |
| --- | --- | --- | --- |
| **Reflected** | current HTTP request (`?msg=`) | immediate response | victim clicks crafted link |
| **Stored** | DB / persistent (comments, nicknames, order details, SMTP mail, social posts) | later responses to *other* users | victim views page |
| **DOM** | client-side JS reads untrusted source → writes to dangerous sink | browser DOM only (may never hit server) | victim clicks crafted URL |

### PoC

- `alert(1)` = classic.
- **Chrome ≥92 blocks `alert()` in cross-origin iframes → use `print()`** (PortSwigger labs flag this).

### Finding XSS

- **Burp Scanner** finds most reflected + stored automatically — first pass.
- **Reflected/Stored (manual):** inject unique canary (`xss1234`) at **every entry point** → find every reflection in response → note **context** → test matching payload.
- **DOM (URL params):** put canary in param → DevTools search DOM → test each hit.
- **DOM (non-URL sources: `document.cookie`, `setTimeout`):** must **review JS source** — scanner does static+dynamic analysis for this.

### Context → first payload

| Context | Payload |
| --- | --- |
| HTML body | `<script>alert(1)</script>` |
| Tags blocked | `<img src=x onerror=alert(1)>` |
| Double-quoted attr | `"><script>alert(1)</script>` |
| Single-quoted attr | `'><script>alert(1)</script>` |
| Unquoted attr | `x onmouseover=alert(1)` |
| Inside `<script>` string | `';alert(1);//` |
| `href`/`src` | `javascript:alert(1)` |
| Iframe (Chrome) | `print()` not `alert()` |

### Defense (for report remediation)

1. **Filter input** on arrival (allowlist)
2. **Encode output per context** — HTML / attr / URL / JS / CSS (the real fix)
3. **Headers:** `Content-Type` + `X-Content-Type-Options: nosniff`
4. **CSP** — last line of defense, often bypassable
5. Framework auto-escape (React/Vue/Angular) — but `dangerouslySetInnerHTML`, `v-html` bypass it
6. `HttpOnly` cookies → reduces cookie theft impact
7. Sanitizer (DOMPurify) for rich HTML

### Two related topics (listed, expand later)

- **CSP** → mitigates XSS impact, often **bypassable** → check for bypass
- **Dangling markup injection** → when full XSS is blocked, capture data cross-domain (incl. **CSRF tokens**) via incomplete markup

### Mnemonic

> **Canary → find reflection → identify context → matching payload → filter bypass → type (R/S/D) → defense (CSP/WAF) → exploit**
Alert blocked? **`print()`**. XSS beats CSRF — **reads the token**.
> 

### Traps

- Reflection ≠ XSS — must **execute**, not just appear
- **DOM XSS** may never appear in server response → search the DOM, not just HTTP history
- CSP present ≠ safe — check bypass
- `alert()` blocked in iframe → **use `print()`**

---

## Exam Tips

- **Always inspect the DOM.** If your input lands in an `href` or `src`, immediately try `javascript:alert(1)`.
- **Clicks required:** Unlike `innerHTML`, `javascript:` URLs require a **user click** to execute. Mention this in your report impact statement.
- **URL Encoding:** Sometimes `:` gets stripped. Try URL-encoding it (`javascript%3Aalert(1)`).
- **If `javascript:` is blocked:** Check if you can break out of the attribute to inject an event handler instead (e.g., `" onmouseover="alert(1)`).
- **jQuery `.html()` vs `.attr()`:** `.html()` parses HTML (use `<img>` payloads). `.attr()` sets raw attribute values (use `javascript:` payloads).
- When a quote is escaped, immediately test if the backslash itself is escaped. Send a single `\` and see if it returns as `\` or `\\`.
- **Regex is tricky:** The `\w+` only matches alphanumeric characters and underscores. If the CSRF token contains special characters (like `+` or `=`), you might need to adjust the regex (e.g., `[^"]+`).
- **`-` (The Minus Sign)**: Because the browser needs a mathematical operator to connect the closed string to the next piece of code, the minus sign steps in. It tells the JS engine: *"Subtract whatever comes next from the string we just closed."*
`\'-alert(1)//`
