# Good & Bad — starter app

A mobile-friendly installable web-app prototype for yearly reflections. Users choose good or bad moments, select multiple options, add their own, write a note, save reflections, and share text using the device share sheet.

## Run it

Open `index.html` in a browser for a quick preview. For install/offline features, host the folder on HTTPS (for example Cloudflare Pages or a static site host), then open it in Chrome on Android and choose **Install app** / **Add to Home screen**.

## Important current limitations

- This is a working front-end prototype. Reflections are stored in browser local storage on the current device.
- The community feed currently shows posts marked public on the same device only. Cross-user posting, accounts, moderation, cloud sync and admin controls need a backend (for example Supabase) before public launch.
- There is no payment processing or advertising integration yet. Add and test these before monetizing.
- This folder is web-app source, not an Android APK/AAB. To publish on Google Play, wrap the hosted app with a maintained Android wrapper such as Capacitor, configure Android signing and build an Android App Bundle (AAB), then complete Play Console testing and policy requirements.

## Suggested production checklist

1. Create Supabase tables for profiles, reflections, reflection_items, likes and reports.
2. Add authentication, Row Level Security and user-owned private reflections.
3. Build a real community feed with reporting, blocking and moderation tools.
4. Add privacy policy, terms, account deletion and content-safety controls.
5. Integrate Google Play Billing for digital subscriptions/features sold in the Android app, following current Play policies.
6. Add ads only after consent/privacy requirements are implemented.
7. Test on multiple Android devices and prepare the signed AAB.
