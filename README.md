# SecureNest

A privacy-first delivery experience where people share a secure link instead of their address.

## Run locally

```bash
npm install
npm run dev
```

## What is implemented

- Premium responsive marketing page with privacy-first product messaging
- Secure delivery approval preview and protected destination states
- Receiver dashboard with delivery activity and privacy score
- Working secure-link flow with copy-to-clipboard feedback
- Mobile navigation, dialogs, buttons, and lightweight toast feedback

## Recommended next build slices

1. NestJS authentication service: email/phone OTP, OAuth, refresh-token rotation, RBAC.
2. PostgreSQL/Prisma domain: encrypted Address Vault, links, parcels, delivery approvals, audit log.
3. Delivery service: one-time invite validation, approval workflow, courier-scoped destination reveal.
4. Mobile receiver/courier apps, live tracking, payments, and safety services.

The frontend deliberately models the key privacy boundary: senders can create a request, but destination disclosure only occurs after receiver approval and only to an assigned courier.
