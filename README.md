# getmyvalue.app — marketing site

Static HTML on Vercel, plus zero-dependency serverless functions in `api/` for the waitlist.
No build step: push to `main` and Vercel deploys.

```
index.html … pricing.html   pages (each keeps its own inline base stylesheet)
privacy / terms / support    standalone legal + support URLs (App Store requirement)
start.html                   link-in-bio / creator campaign page (noindex)
assets/config.js             ← the one switch: pre-launch ⇄ live
assets/site.js               waitlist, referrals, CTA routing, app handoff, analytics, chart
assets/site.css              shared components (loaded after each page's inline CSS)
api/                         waitlist, confirm, unsubscribe, send-link, contact
```

## Pre-launch ⇄ live switch

Edit `mode` in `assets/config.js` and deploy. Every primary CTA (links marked `data-cta` and blocks marked `data-wl`) changes with it:

| | `prelaunch` (now) | `live` |
|---|---|---|
| Top bar | Hidden until the confirmed count reaches `waitlistMinToShow`, then a progress bar: "X of the first 1,000 founding members" | "MyValue is on the App Store" |
| CTA labels | "Join the waitlist" | The product label stored in `data-live-label` (e.g. "Start free", "Go Plus — $5.99/month") |
| Hero and closing CTAs | Email → waitlist, referral link, queue position | iPhone: App Store badge · desktop: QR code + "Email me the link" · Android: send the link to an iPhone |
| Header, pricing CTAs | Scroll to the waitlist | iPhone: straight to the App Store |
| Mobile banner | none | Safari: native Smart App Banner · other browsers: fallback banner |

To preview either mode without changing anything, add `?preview=live` or `?preview=prelaunch` to any URL. If `mode` is `live` but `appStoreUrl` is empty, the site stays in pre-launch and logs an error.

### Launch-day checklist
1. In `assets/config.js`, set `appStoreUrl`, `appleProviderToken` (App Store Connect → Analytics → Campaigns), and `customProductPages` (utm_source → ppid). Then set `mode: 'live'`.
2. Download the official badge from Apple Marketing Tools to `assets/app-store-badge.svg` and set `appStoreBadgeSrc`. Apple's guidelines require the official artwork; the text badge is only a placeholder.
3. In every page's `<head>`, uncomment `<meta name="apple-itunes-app" content="app-id=…">` and add the real id. Safari only reads this tag from the HTML, so it can't be set from JS.
4. Set the `APP_STORE_URL` env var (used by `/api/send-link`).
5. Send the launch email to confirmed waitlist members who haven't unsubscribed (`wl:u:*` where `confirmed=1` and `unsub` is not set).

## App Store (live since December 2026)
The site is in **live mode** (`mode: 'live'` in `assets/config.js`). The app is iPhone-only, at
https://apps.apple.com/us/app/my-value/id6796742420 (app ID `6796742420`).
- Every former waitlist slot (`[data-wl]`) contains a static official App Store badge in the HTML. `site.js` then upgrades it per device: on iPhone, the badge; on desktop, a QR code plus the badge; on Android, a "for iPhone" note plus the badge.
- Safari shows Apple's Smart App Banner from `<meta name="apple-itunes-app" content="app-id=6796742420">` in every page. Other mobile browsers on iPhone get the fallback banner from `site.js`.
- App Store links get campaign tokens (`ct=` from the visitor's `utm_campaign`/`utm_source`), so installs show up by source in App Store Connect analytics. Set `appleProviderToken` in config to complete that.
- The waitlist is switched off: LaunchList is removed from every page and from the Content-Security-Policy. The old engine in `api/` is unused.
- If an Android app ships, set `playStoreUrl` and `playStoreBadgeSrc` in config, and update the Support FAQ and the structured data's `operatingSystem`.

## Domain, SEO and security
- **One host:** `https://www.getmyvalue.app`. The apex 308-redirects there, so canonicals, `og:url`, `og:image`, the sitemap and JSON-LD all use `www`. Don't reintroduce apex URLs; a canonical that redirects is a mixed signal to Google.
- `myvalue-nine.vercel.app` gets `X-Robots-Tag: noindex`, so it never competes in search. Old Framer routes (`/privacy-policy`, `/terms-of-service`, `/contact-page`) 308 to the new pages.
- `sitemap.xml` lists indexable pages only. `/blog` and `/start` are `noindex`. Update `<lastmod>` when a page changes meaningfully. `robots.txt` blocks `/api/` and `/start`.
- Search Console is verified two ways: `googlef39e8242efa336cf.html` and the meta tag on the homepage. Keep both.
- **Security headers** (all in `vercel.json`): HSTS with subdomains and preload, a Content-Security-Policy, nosniff, frame protection, COOP, a locked-down Permissions-Policy, and `noindex` on `/api/*`. Contact info for security reports is at `/.well-known/security.txt` (renew `Expires` yearly).
- **Adding a third-party script** (a new tag in Tag Manager, a chat widget, etc.): add its domains to the matching CSP directive in `vercel.json` (`script-src`, `connect-src`, `img-src`, `frame-src`, `font-src`), or the browser will block it. Check the browser console for "Refused to…" errors after publishing.
- The QR-code library from jsDelivr is pinned with Subresource Integrity in `site.js`. If you change its version, update the `integrity` hash.

## Private-beta count
The "In private beta with N collectors" lines load N from `GET /api/waitlist`. Set it in the Upstash console with `SET site:beta_testers 42`, which takes effect within a minute and needs no deploy. `BETA_TESTERS` in the environment also works as a fallback. With no value set, the lines stay hidden, so a stale number never shows.

## Waitlist engine (`api/`), retired
Not used by any page since the App Store launch; kept for reference.


- `POST /api/waitlist` takes an email. The response includes the queue position and a unique referral link, and the person gets a double opt-in email. The endpoint also accepts a plain form post, so signup still works without JS.
- `GET /api/confirm?token=` confirms the address. Only at that point does the referrer move up `REFERRAL_BOOST` places, so fake emails can't be used to jump the queue. Clicking the link twice has no extra effect.
- `GET /api/waitlist` returns the confirmed count shown in the progress bar (CDN-cached for 60s). The number stays hidden until it reaches `waitlistMinToShow`.
- `GET /api/unsubscribe?token=` gives one-click unsubscribe (RFC 8058). Every email has a List-Unsubscribe header and the postal address in the footer (CAN-SPAM).
- Rate limits per IP: 8 signups, 5 contact messages, and 5 send-link requests per hour. Forms also have a honeypot field.

### Environment variables (Vercel → Settings → Environment Variables)
| Name | Purpose |
|---|---|
| `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN` | Storage. The Vercel Marketplace Upstash/KV integration sets `KV_REST_API_URL`/`KV_REST_API_TOKEN`, and those work too. |
| `RESEND_API_KEY`, `MAIL_FROM` | Email. Verify the getmyvalue.app domain in Resend first. |
| `MAIL_POSTAL_ADDRESS` | Physical address for the email footer. CAN-SPAM requires it. |
| `SITE_URL` | `https://getmyvalue.app` |
| `CONTACT_TO` | Inbox for the contact form |
| `APP_STORE_URL` | Live mode only |
| `REFERRAL_BOOST` | Optional. Places gained per confirmed referral (default 10). |

If Redis or email isn't configured, signup returns `503 not_configured` and the form shows a retry message. Signups are never silently dropped.

## Analytics
`site.js` sends the brief's named events (`waitlist_submit`, `waitlist_confirm`, `referral_share`, `referral_signup`, `badge_click_ios`, `badge_click_android`, `qr_view_desktop`, `sendlink_submit`, `pricing_view`, `category_page_view`, `faq_expand`) to `window.dataLayer`. It also forwards them to Plausible, gtag, or PostHog if one of those snippets is on the page. No provider is installed yet. Add `?debug=1` to any URL to log events to the console. If the provider you add sets cookies, you'll also need a consent banner.

## Logo
The mark is a vector trace of the supplied PNG. It's inlined as SVG in every header and footer (`fill: currentColor`). Standalone files: `assets/logo-mark.svg`, `favicon.svg` (adapts to light and dark mode), `favicon-32.png`, `apple-touch-icon.png`, `logo.png` (JSON-LD), and `og-image.png`.
