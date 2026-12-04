# Website

Marketing site and checkout for the packaged apps. Next.js (App Router) + Tailwind, hosted on Vercel, payments with
Stripe Checkout.

```bash
npm ci
npm run dev        # http://localhost:3000
npm run typecheck  # tsc --noEmit
npm test           # unit tests
npm run build
```

- **Name, domain, links, support email:** `src/config/site.ts` (the product name appears only there).
- **Prices:** `src/config/pricing.ts`.
- **All page copy:** `src/content/en.ts`. To add Swedish, add `sv.ts` with the same shape and register it in `src/content/index.ts`.
- **Payments:** `src/app/api/checkout/route.ts` creates the Checkout Session, `src/app/success/page.tsx` verifies it
  with the Stripe API and shows the downloads, `src/app/api/webhook/route.ts` receives Stripe's events.
  Without `STRIPE_SECRET_KEY` the site runs in demo mode. Setup: [STRIPE_SETUP.md](STRIPE_SETUP.md).
- **Downloads:** `downloads` in `src/config/site.ts`. The Mac and Windows installers (about 4 GB each, over GitHub's 2 GB
  release-file limit) link to Google Drive (update the links there when a new version is uploaded); the Android APK
  links to `https://github.com/frinklehq/MeetingNotes/releases/latest/download/MeetingNotes.apk`, uploaded by the
  release workflow. `DOWNLOAD_URL_MAC`, `DOWNLOAD_URL_WINDOWS` and `DOWNLOAD_URL_ANDROID` override them without a code
  change (a redeploy is enough).

On Vercel the project's **Root Directory** is `website`.
