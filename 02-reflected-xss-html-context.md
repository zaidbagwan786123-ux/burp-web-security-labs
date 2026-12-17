# Reflected XSS into HTML Context

## Summary
A reflected cross-site scripting (XSS) vulnerability exists on the `GET /` endpoint via the `search` parameter, where untrusted input is reflected directly into the HTML response without encoding.

## Target & Parameter
- **Endpoint:** `GET /`
- **Parameter:** `search`

## Steps to Reproduce
1. Capture a search request in Burp Suite Proxy (`GET /?search=test`), send it to **Repeater**, and turn **Intercept** off.
2. Replace `search=test` with `search=<script>alert(1)</script>`, click **Send**, and confirm `<script>alert(1)</script>` appears unencoded in the `200 OK` HTML response.
3. Open the crafted URL in Burp's built-in browser to verify JavaScript execution (`alert(1)`).

## Impact
An attacker can craft a link containing malicious JavaScript that executes in a victim's browser session when visited, risking session exposure or unauthorized actions in the victim's context.

## Remediation
Apply context-aware HTML output encoding before rendering user input in HTML responses (for example, escaping `<`, `>`, `&`, `"`, and `'`) and enforce a Content Security Policy (CSP).
