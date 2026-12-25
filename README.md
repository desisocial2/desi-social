# Desi Social v1 — starter prototype

## What's working
- Responsive social-feed layout for desktop and mobile
- Create text posts and attach a local image/video
- Like/unlike, comment, share (where browser sharing is supported)
- Basic search across demo posts
- Demo navigation for Reels, Friends, Chat, Live Video, Creator Monetization and Profile
- Saves demo posts in this browser using localStorage
- PWA manifest and service worker for installable-web-app groundwork

## Run it
1. Extract this ZIP.
2. Open `index.html` in a modern browser for a quick local preview.
3. For PWA install/offline support, host the folder on HTTPS (or run a local web server); service workers do not work from every `file://` URL.
4. On Android Chrome, open the hosted site and choose **Install app** / **Add to Home screen**.

## Important limitations
This is a front-end prototype, not a production social network. Data is local to one browser/device. Login, cloud database, cross-user feed, real-time chat, real live streaming, moderation/reporting, creator payouts, ad network, privacy controls and production security are not implemented. The Reels/Chat/Live/Monetization screens are labeled demo placeholders. Do not collect real user data or accept payments with this prototype.

## Next production steps
1. Choose a backend (e.g. Supabase or Firebase) and configure authentication.
2. Add database tables for profiles, posts, follows, reactions, comments and messages.
3. Add secure media storage, upload limits and video transcoding.
4. Add reporting/blocking, content moderation, age/safety controls, privacy policy and terms.
5. Add real-time chat and a managed live-video provider.
6. Implement creator eligibility, ad integrations, tax/payment compliance and payout controls.
7. Package the shared product as an Android app (e.g. Flutter/React Native or a trusted PWA wrapper), then test and publish through Google Play.

## Suggested initial product rules
- Users must verify email or phone before posting.
- Users control public/private profile and who can message them.
- Provide report, block and delete options from day one.
- Keep creator monetization disabled until identity, fraud and payout checks are ready.
