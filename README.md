# PAY & SEND V2

## Deploy
1. Enable Firebase Email/Password authentication in the existing project.
2. Generate a Firebase Admin service account JSON in Firebase Console > Project settings > Service accounts. Never commit or share this file. Store the full JSON as Vercel `FIREBASE_SERVICE_ACCOUNT` (one line), `FIREBASE_DATABASE_URL` as your existing database URL, `FIREBASE_WEB_API_KEY`, `FIREBASE_AUTH_DOMAIN`, and `FIREBASE_PROJECT_ID` from your existing web config. Redeploy after adding variables.
3. Deploy this folder to Vercel (Git repository recommended). API routes require a Vercel Node function, not static hosting.
4. Publish database.rules.json to the existing RTDB only after confirming no other app relies on the existing rules. These rules deny direct client access; this app uses the Admin SDK on the server. Add `payments` / `uid` index.
5. On your own computer with Node installed, run `npm install`, set `GOOGLE_APPLICATION_CREDENTIALS` to the service account JSON path, then run `npm run admin`. This privately creates the admin username and password and assigns the admin custom claim. Do not run this from a public endpoint. Use /admin to sign in.
6. Optional email: configure `RESEND_API_KEY`, `ADMIN_EMAIL`, and verified `FROM_EMAIL`. Without these, dashboard submissions still work but no email is sent. Verify your sender domain with Resend. Email is best effort and failures are recorded on the payment. Use dashboard as the source of truth.

## Notes and limitations
- Username/password uses a server-created synthetic Firebase email internally. Customer accounts have no email recovery in this version; admin must reset passwords using a trusted process. The registration endpoint is public and should receive rate limiting / App Check before production.
- OCR uses Tesseract CDN; accuracy varies. Required fields: amount, currency, date, recipient, reference. Other fields are optional. Customers cannot edit extracted values, but a malicious client can fabricate requests; admin must verify receipts independently. No bank verification is provided.
- Receipt images are stored in RTDB as compressed data URLs (max 700,000 characters), not Firebase Storage. This can grow database usage and should be replaced with suitable storage/retention controls for scale. Images are visible to admins only. Avoid sensitive screenshots. No deduplication or durable email retry is included.
- Spending uses confirmed records, grouped by currency. Month is based on submission time, not OCR date. No chart or search is implemented in this starter. Test all routes, rules, OCR and email before production. No live deployment or testing has been performed.
