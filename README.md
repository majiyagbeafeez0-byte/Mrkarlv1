# MR KARL V1

A responsive, original-branded bot-platform starter inspired by the broad feature categories of the reference site. It is not a copy of the original site's code, assets, or backend.

## Included
- Responsive dark dashboard and navigation
- Email/password registration and sign-in
- Password hashing with bcrypt
- HTTP-only signed session cookie
- MongoDB user and project records
- Starter project creation (up to 3 per user)
- Admin overview endpoint
- Rate-limited authentication endpoints
- Basic API health endpoint

## Not enabled yet
- Live WhatsApp pairing / QR linking
- WhatsApp session storage or bot execution
- Channel actions, payment processing, premium billing
- Community messaging and production admin controls

These features need separately configured, approved integrations and production review. The deploy form currently saves a project record only; it does not request a WhatsApp number, pairing code, QR code, PIN, or account credentials.

## Requirements
- Node.js 20+
- MongoDB database

## Run locally
1. Copy `.env.example` to `.env`.
2. Add your MongoDB connection string.
3. Set `JWT_SECRET` to a random secret of at least 32 characters.
4. Set `ADMIN_EMAIL` to the email address you will use for the admin account.
5. Install and run:

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

The first account registered with the configured `ADMIN_EMAIL` receives the admin role. Keep that email private and configure it before creating accounts.

## Production checklist
- Set `NODE_ENV=production` and `COOKIE_SECURE=true` behind HTTPS.
- Use a strong unique JWT secret and keep `.env` out of version control.
- Restrict CORS to your exact frontend origin if frontend and API are hosted separately.
- Add email verification, password reset, CSRF protection, audit logging, backups and monitoring before public launch.
- Configure provider integrations only through server-side secrets. Never ask users to share their WhatsApp verification codes, PINs or session files with the site.
- Review applicable platform terms and local laws before enabling any third-party integration.

## Deploy
Works on hosts that support Node.js apps. Set the environment variables from `.env.example`, use `npm install` for build/install and `npm start` as the start command.
