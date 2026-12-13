# 360bsn.com — Security plan for the production build

This plan applies to the real build (Next.js web app, customer portal, partner portal and the future mobile app). The HTML previews in this repository are design demos only and hold no real data.

## 1. Payments (Network International, Tabby, Tamara)
- **Hosted payment page / hosted fields only.** Card numbers are typed on Network International's PCI DSS-certified page or secure fields, never on our servers. This keeps us in the lightest PCI DSS scope (SAQ A).
- **3-D Secure** on every card payment.
- **Amounts are set on the server.** The browser never decides the price; the order total is recalculated from the price list on the server before the payment is created.
- **Webhooks are verified.** Payment confirmations are accepted only with a valid signature, then checked against the gateway API before an order is marked paid. Each payment has an idempotency key, so a retry can never charge twice.
- **Pay-by-link** links are single-use, expire, and are tied to one invoice and amount.
- **Tabby / Tamara** use their official checkout redirects and server-side confirmation.
- No card data, CVV or full card numbers are ever logged or stored. Only the gateway's payment reference is kept.

## 2. Accounts and sign-in
- Members-only checkout (no guest payments), as decided.
- Sign-in with **email or mobile + one-time code**, and **passkeys / Face ID / fingerprint** on supported devices.
- **Two-step verification required** for partners and staff; optional but encouraged for customers, and required before changing bank details or downloading sensitive documents.
- Sessions in secure, HttpOnly, SameSite cookies; short-lived tokens in the mobile app stored in the device's secure storage (Keychain / Keystore).
- Rate limits and lockouts on sign-in, OTP and password reset; bot protection (Cloudflare Turnstile) on public forms.
- Role-based access: customer, partner, consultant, finance, admin. Every API checks the user owns the record it asks for.

## 3. Documents vault (licences, visas, Emirates IDs, invoices)
- Files stored in private, encrypted object storage (AES-256 at rest), never public.
- Downloads only through **short-lived signed links** after a permission check.
- Uploads: type and size limits, virus scanning, images re-encoded, filenames never trusted.
- Sensitive numbers (passport, Emirates ID) encrypted at field level in the database and masked in the interface.
- Every view, download and share is written to an audit log the customer can see.

## 4. Web app hardening
- HTTPS only with HSTS (preload), TLS 1.2+.
- Security headers: Content-Security-Policy (no inline scripts, nonces), X-Frame-Options/frame-ancestors, Referrer-Policy, Permissions-Policy, X-Content-Type-Options.
- CSRF protection on all state-changing requests; strict input validation (Zod) on every API.
- Cloudflare WAF, DDoS protection and rate limiting in front of the app.
- Secrets only in the hosting provider's secret store; never in code or the repository.
- Dependencies scanned automatically (Dependabot / npm audit); OWASP Top 10 review before launch; external penetration test before going live with payments.

## 5. Privacy and compliance
- Follows the UAE Personal Data Protection Law (PDPL): clear privacy notice, consent for marketing, data shared with banks/lenders only with the customer's consent.
- Data hosted in-region where possible; documented data retention (e.g. tax records kept 7 years, then deleted).
- Customers can export or request deletion of their data, subject to legal retention rules.

## 6. Monitoring and recovery
- Centralised logs and alerts for failed sign-ins, payment mismatches and unusual downloads.
- Daily encrypted backups with tested restores; point-in-time recovery for the database.
- Incident response plan: who is called, how customers are informed, within what time.

## 7. Mobile app (customer portal)
- Built on the same secure API as the web portal (PWA first, then iOS/Android with React Native/Expo).
- Biometric unlock, auto-lock after inactivity, screenshot blocking on document screens, certificate pinning, no documents cached unencrypted on the device.
- Push notifications contain no sensitive data (e.g. "A new document is ready" — not the document itself).
