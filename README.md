# Juja Boda Express

A premium, responsive corporate website for a Kenyan-rooted mobility technology company with an international outlook. This is a website project only; it does not modify or replace the Android application or its backend.

## Run locally

Requirements: Node.js 24 or newer and npm.

```bash
npm install
npm run dev
```

The Vite server serves the website at the local address shown in the terminal. Contact submissions are handled by a Vercel Function, so test that route with `vercel dev` after linking the folder to the intended Vercel project.

## Production build

```bash
npm run build
npm run preview
```

The build runs TypeScript checks, creates the optimized Vite site in `dist/`, and writes route-specific HTML metadata for all 13 pages. `npm run check` runs the TypeScript checks without building.

## Pages

- Home
- About Us
- Our Services
- For Customers
- Become a Driver Partner
- Business and Enterprise
- Investors
- Strategic Partnerships
- Careers
- Support
- Safety
- Privacy Policy
- Terms and Conditions

## Service status and company facts

No service is presented as live. Motorcycle ride-hailing availability is listed as awaiting confirmation; parcel delivery, scheduled transportation, corporate mobility and additional services are marked as planned. The customer page does not accept bookings. App imagery is an interface concept, not a screenshot of a released application.

The rider section states a 10% platform commission on completed ride fares, with 90% allocated to the rider before other adjustments. It does not promise income. No investors, funding, valuation, operating statistics, contracts or service areas are claimed.

## Contact forms

The website includes general enquiry, driver interest, investor enquiry, partnership, careers and customer complaint forms. The frontend and `/api/contact` validate submissions. The endpoint applies same-origin checks, a 16 KB request limit, field cleanup, a hidden honeypot and a limit of five attempts per minute per hashed client address.

Contact delivery is intentionally disabled. With the default configuration, a valid enquiry returns a clear message that it was not sent or stored. No email address is displayed or invented. To connect an official intake service later, configure these **server-only** Vercel environment variables after the company selects and verifies its mailbox and provider:

```env
CONTACT_DELIVERY_ENABLED=true
CONTACT_WEBHOOK_URL=https://your-approved-intake-service.example/endpoint
CONTACT_WEBHOOK_SECRET=your-server-only-secret
```

The receiving endpoint must use HTTPS, validate the bearer secret, accept the JSON payload, and return a successful HTTP status only after it has accepted the enquiry. Keep the variables out of frontend `VITE_*` settings. Until these values are configured, the website does not report an enquiry as delivered.

The current rate limit is held in each running function instance. It is a useful baseline, but it is not a shared limit across regions or instances. Before promoting the site broadly, configure a Vercel Firewall rate-limit rule or another shared rate-limit service. The function does not retain form submissions or log their contents.

Copy `.env.example` only for local configuration. Never commit `.env` files or secrets.

## Photography and app imagery

The image configuration is centralized in `src/config/images.ts`. Responsive WebP versions are in `public/images/`; each content image is lazy-loaded, and the hero image loads eagerly. A branded Open Graph image is at `public/og-image.webp`.

All current photos are illustrative stock images, not Juja Boda Express staff, customers or operations. Photographer and source links are recorded in `src/config/images.ts`:

- Pexels images by Taiye Salawu, Thang Nguyen, Luis Sevilla and Vitaly Gariev. See the [Pexels license](https://www.pexels.com/license/).
- Nairobi skyline by imsogabriel on Unsplash. See the [Unsplash license](https://unsplash.com/license).

Replace these assets with approved company photography and official app screenshots when available. Keep the `illustrativeCaption` and visible photo disclosure until the photos genuinely depict approved Juja Boda Express material.

## SEO and accessibility

- Page-specific title, description, canonical, Open Graph and social-card metadata are written into each page's HTML during build and updated during in-app navigation.
- `public/sitemap.xml`, `public/robots.txt`, an organization JSON-LD block, semantic landmarks, descriptive image alternatives, keyboard focus styles, skip navigation and reduced-motion handling are included.
- `vercel.ts` defines the Vite build output and security response headers. The build emits route-specific HTML pages, and `public/404.html` provides a real HTTP 404 page for unknown paths. Public images use a one-hour cache because their filenames are not content-hashed.

## Deploy to Vercel

Vercel auto-detects Vite. The production build command is `npm run build`, with `dist` as the output directory. The project uses a Vercel Node.js Function at `api/contact.ts`; do not publish the website as a static-only upload if forms are expected to show the server response.

For an ongoing Git-based deployment, connect this directory to the intended repository and Vercel project, then confirm the selected project before linking. For a review deployment from a local checkout:

```bash
vercel link
vercel dev
vercel deploy
```

Review the preview before using `vercel --prod`. To use `https://jujabodaexpress.co.ke`, add the domain to the reviewed production project in Vercel and apply the DNS records Vercel provides at the domain registrar. Vercel provisions HTTPS after DNS verification. Do not change nameservers unless the domain owner intends to move DNS hosting.

The production project should use Node.js 24.x or another supported LTS version and keep the form-delivery variables unset until an official company mailbox and sending or intake provider are ready.

## Environment example

`.env.example` documents the optional server-side contact configuration. No database, email provider, payment service, customer application, rider application or analytics provider is provisioned by this website project.

## Legal content

The privacy and terms pages are honest launch drafts. They call out missing legal-entity and contact details rather than inventing them. Have the company review and complete them before enabling contact delivery or launching customer services.
