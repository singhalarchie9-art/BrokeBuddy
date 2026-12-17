# BrokeBuddy (installable phone app / PWA)

Files: index.html, manifest.json, sw.js, icons/

## Quickest: Netlify (free, ~3 minutes)
1. Go to https://app.netlify.com/drop (create a free account if asked).
2. Drag this whole unzipped folder onto the page.
3. You get a link like https://something.netlify.app. Open it on your phone.
4. Android Chrome: menu (three dots) > "Install app". iPhone Safari: Share > "Add to Home Screen".

## Alternative: GitHub Pages
1. Create a GitHub repo, upload all files (keep the icons folder).
2. Settings > Pages > Deploy from branch (main, root).
3. Open the Pages link on your phone and install as above.

## Make a real Android APK (optional)
1. Host the app first (above), then open https://www.pwabuilder.com
2. Paste your link, click Start, then Package for stores > Android.
3. Download the APK and install it on your phone.

## Test on a laptop first
Run in this folder:  python3 -m http.server 8000
Open http://localhost:8000  (service worker works on localhost).

## Notes
- It must be served over HTTPS (or localhost) for install and offline to work. Opening index.html directly as a file will still run the app, just not as an installable PWA.
- Data is stored in the phone's browser (localStorage). It is not synced between devices.
- The "Fresh take" AI button and reading payment screenshots rely on Claude and only work inside Claude. Outside it, the AI text falls back to the built-in summary, and screenshot reading shows a friendly error. Import by file or pasted text works everywhere.
- After you change index.html, bump CACHE in sw.js (brokebuddy-v2) so phones pick up the update.

## Monetization (what is built, and what is still needed)
Built in this version:
- Free vs Plus plans, a paywall, a 7-day trial flow, and feature limits (Money Weather beyond 3 days and Craving Pacts, more than 1 sync a month, more than 1 group, more than 2 goals).
- First-run tour and a plain-language "How is this calculated?" note.
- The checkout is a DEMO. No real payment is taken and the plan is stored only on the phone, so anyone could bypass it.

Needed before charging real money:
1. A backend with accounts and a database (for example Supabase or Firebase) so plan status lives on a server, not the phone.
2. A payment provider with server-side verification: Razorpay or Stripe on the web (UPI AutoPay for India). If you ship through Google Play, in-app subscriptions generally must use Google Play Billing. Check the current Play policy.
3. A privacy policy, terms, consent and data-deletion flow (India: DPDP Act 2023). You handle financial data, so get legal advice.
4. Do not present partner products (cards, loans, investments) as advice. Label sponsored content clearly. Regulated recommendations can need RBI or SEBI compliance.
5. If you add a server-side AI feature, budget for per-user AI cost and keep API keys on the server only.
