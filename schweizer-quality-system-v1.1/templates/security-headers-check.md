# Security Headers Check

**Datum:** YYYY-MM-DD  
**URL:**  

## Schnellcheck (Command)

```bash
curl -sI https://example.com | sed -n '1,40p'
```

## Erwartete Header (Baseline)

- [ ] Strict-Transport-Security (HSTS) *(nur wenn HTTPS stabil, ideal inkl. includeSubDomains)*
- [ ] Content-Security-Policy (mind. Report-Only zu Beginn; später Enforce)
- [ ] X-Content-Type-Options: nosniff
- [ ] Referrer-Policy (z. B. strict-origin-when-cross-origin)
- [ ] X-Frame-Options **oder** CSP `frame-ancestors` (Clickjacking)

Optional (projektabhängig):
- [ ] Permissions-Policy (nur benötigte Features erlauben)
- [ ] Cross-Origin-Opener-Policy / Cross-Origin-Resource-Policy (wenn relevant)

## Ergebnis
- Status: PASS / PASS mit Findings / FAIL
- Findings:
  - 
