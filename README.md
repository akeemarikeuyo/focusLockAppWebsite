# omaLOCK website

The website for omaLOCK (formerly Focus Lock App), served at **akanniola.com/omalock**.

- `omalock/index.html`: the landing page
- `omalock/privacy.html`: privacy policy (the URL used in the app and in Play Console)
- `omalock/support.html`: help and contact
- `vercel.json`: clean URLs (`/omalock/privacy`), `/` redirects to `/omalock`, and security headers

Plain HTML and CSS: no framework, no build step, no scripts or trackers. The Content-Security-Policy
in `vercel.json` blocks third-party scripts, so keep it that way.

## Deploy

This repo is already a Vercel project (`focus-lock-app-website.vercel.app`). Pushing to `master`
deploys it. Check `https://focus-lock-app-website.vercel.app/omalock` after deploying.

## Serve it at akanniola.com/omalock

In the **akanniola.com** project (`web_portfolio`), add these rewrites to its `vercel.json`:

```json
{ "source": "/omalock", "destination": "https://focus-lock-app-website.vercel.app/omalock" },
{ "source": "/omalock/:path*", "destination": "https://focus-lock-app-website.vercel.app/omalock/:path*" }
```

## Keep the privacy policy accurate

The policy describes what omaLOCK 2.0.0 actually sends: Firebase Analytics, Crashlytics, AdMob (with
Google's consent form in the EEA/UK), Firebase Cloud Messaging, the coach (Gemini via Firebase AI Logic)
and the optional email sign-up. If the app starts collecting something new, update `privacy.html`, its
"Last updated" date and the Play Console Data safety form before releasing.

## Credits

Headings use [Fraunces](https://github.com/undercasetype/Fraunces) (SIL Open Font License,
`omalock/fonts/OFL.txt`), self-hosted so no font service sees visitors.
