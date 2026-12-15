# MyJoli

Part-time and full-time vacancies at local shops in Kerala.

## Stack
- Plain HTML, CSS and JavaScript (ES modules), no build step
- Firebase Auth (Google and phone OTP) and Cloud Firestore
- Hosted on Netlify, source on GitHub
- Installable as a PWA

## Local preview
Run `npx serve .` (or any static server) from the project root. Firebase sign-in needs `localhost` or an https domain, so do not open `index.html` directly from disk.

## Releasing
1. Bump `CACHE` in `sw.js`.
2. Commit and push to `main`. Netlify deploys automatically.

## Security notes
- The Firebase web config in `js/firebase-config.js` is public by design. Security comes from `firestore.rules` and Firebase App Check.
- Never put payment secret keys or admin credentials in this repository.
