# ClipZone launch foundation

Brand: ClipZone
Preferred domain: clipzone.com
Monetization: advertising + freemium subscriptions
Visual identity: black, white, bright yellow, iOS-style glassmorphism

## Included
- Responsive Vite website and browser-based FFmpeg video splitting.
- Drag/drop local video upload; 3/5/10 clip choices; 9:16, 1:1 and 16:9.
- Express API starter with Paystack hosted-checkout initialization.
- Paystack webhook HMAC-SHA512 signature verification.
- PostgreSQL payment-event schema.
- Environment variable template.

## Run the frontend
Node.js 20+:
1. `npm install`
2. `npm run dev`
3. Open the Vite URL shown in terminal.

## Run API locally
1. Copy `.env.example` to `.env`.
2. Add your Paystack TEST secret key and test plan codes.
3. Create a PostgreSQL database and run `server/schema.sql`.
4. `npm run server`
5. Configure your local frontend proxy or call the API at port 8787.

## Important production gaps — do not launch billing until these are completed
- Add real user authentication and server-side entitlements. Do not grant Pro based on a browser flag or an email supplied by the client.
- Extend webhook handling for subscription.create, invoice.payment_failed, subscription.disable and cancellation events; reconcile events with Paystack's API and maintain an idempotent subscription state table.
- Add CSRF/rate limiting, request validation, logging, monitoring, backup, abuse controls and data-retention rules.
- Create Paystack plans in your merchant dashboard and set plan codes in server secrets. Test with Paystack test keys before switching to live keys.
- Add a user account/billing portal and enforce Free/Pro limits in server-side processing endpoints.
- Add Google AdSense only after approval. Replace ad placeholders with the official AdSense code and publisher/client identifiers. Keep ads clearly separated from controls and downloads.
- Add privacy policy, terms, cookie/consent handling, copyright/takedown process and contact details.
- Move large video processing to a queue-based server/worker with temporary object storage and quotas. Current FFmpeg processing is browser-side and best for modest-sized uploads.
- Link importer for TikTok/Instagram/YouTube is not implemented; only add compliant official/authorized integrations. Current link field is a placeholder.
- Add automated tests and security review before production.

## Hosting/domain
For a static frontend, build with `npm run build` and publish the `dist` directory. Vite's Cloudflare Pages deployment docs describe Git-based deployment. Add `clipzone.com` in Cloudflare Pages custom domains and configure the registrar nameservers/DNS as instructed. The domain must be registered and controlled by you.

The Express API needs a Node-compatible host; do not deploy it as a static Pages asset. Put API behind `api.clipzone.com` and configure HTTPS/CORS to allow only the production site.

## Monetization notes
- Free tier: ad-supported; enforce daily limits in backend.
- Pro tier: ad-free and higher limits; enforce entitlement server-side.
- Suggested launch prices are hypotheses, not validated market prices.
- Google AdSense approval and a Paystack merchant account are external account approvals; this repository cannot create them.
