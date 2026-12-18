# NovQdesk panel login

Safe first step shipped in app: Account -> NovQdesk Panel opens
https://desk.novq.org/panel/ in the system browser. No password is typed
into or stored by the app yet.

Panel API (private panel app, deploy separately):
- POST /panel/api/login JSON {username,password} -> {token,role,expires}
  Token is HMAC-signed, 7-day expiry; passwords checked against existing
  pbkdf2 hashes only. Rate-limit/recovery/2FA still required before
  customer rollout.
- GET /panel/api/devices with Authorization: Bearer <token> -> devices
  (admin: all; customer: own devices only, no heartbeat tokens).

Next app step after panel API deploy + rate limiting: in-app sign-in,
store only the token in platform secure storage, show account devices in
Address book, sign-out deletes token. Never store the password.
