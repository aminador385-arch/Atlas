# Atlas — Render deployment starter

Static-site deployment starter for Render. The app is currently a front-end prototype; payment collection is intentionally not enabled.

## Deploy
1. Create a GitHub repository and upload the contents of this folder (`index.html`, `render.yaml`, `README.md`).
2. In Render, choose **New + → Blueprint**, connect that GitHub repository, and deploy the `render.yaml` blueprint.
3. Render will provide an HTTPS `onrender.com` URL. Test map tiles, weather, satellite, USGS and NASA feeds there.
4. To use a custom domain, add it under the Render service's **Settings → Custom Domains**, then follow Render's DNS instructions.

## Before accepting real payments
- Secure merchant/business onboarding and approval from the chosen payment provider.
- Keep payment credentials on a server-side service (never in this static page or in GitHub).
- Implement server-side payment creation and verification, order storage, subscription entitlements, refunds and audit logs.
- Publish accurate terms, privacy, pricing, cancellation/refund and customer-support information.

Current demo plans and lead capture are illustrative only. Lead requests currently stay in the visitor's browser local storage; they are not sent to you. Don't advertise this as accepting payments.

## Install as an app (PWA)
After deploying on the Render HTTPS URL, open it on a phone. On supported browsers use the **Install app** button, or the browser menu's **Add to Home Screen** option. The PWA shell can reopen when offline, but live maps/weather require internet.

## BaridiMob / BaridPay
The app does not initiate CCP transfers or accept personal account details. To enable official merchant QR payments, first obtain a merchant BaridPay QR/account from Algérie Poste and confirm the sales/business requirements. Only then should a payment screen be added. For subscriptions, payment confirmation and entitlement activation must be server-verified; do not rely on a screenshot or a user-submitted transfer claim.
