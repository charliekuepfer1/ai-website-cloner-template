# Contact — Wix Build Spec
> Mirrors homepage design 1:1. The quote form section (screenshot 2) is the booking funnel — build it carefully.

## Build Decisions Auto-Made
- **Internal links (Q2):** Auto Detailing + Paint Correction + Ceramic Coating (Contact is the conversion endpoint, so it links back to all services).
- **BOOK ONLINE destination (Q4):** Square external booking flow. Page also offers an on-site quote form (matches the homepage form section).
- **Form section:** the "Submit This Form For a Personalized Quote!" block from homepage screenshot 2 lives on this page as the primary conversion mechanism. Fields exactly match homepage.
- **3-Card Service Grid:** added per spec rule ("reuse on Contact as cross-link block").

## SEO Metadata
- **URL slug:** `/contact`
- **Title tag (≤60):** Contact Premier Detailing | Car Detailing in Stratford, ON
- **Meta description (140–160):** Get a personalized quote for mobile car detailing in Stratford, ON. Book online, call (519) 778-1310, or email premierdetail.stratford@gmail.com.
- **Primary keyword:** car detailing Stratford contact
- **Secondary keywords:** book car detailing Stratford, car detailing quote Stratford ON, mobile detailer contact Stratford, Premier Detailing Stratford phone
- **H1:** Contact Premier Detailing in Stratford, ON

## JSON-LD Schema
Paste into Wix → Page Settings → Advanced SEO → Custom Code (Head):

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "@id": "https://premierdetailing.ca/#localbusiness",
  "name": "Premier Detailing",
  "image": "https://premierdetailing.ca/images/premier-detailing-logo.png",
  "telephone": "+1-519-778-1310",
  "email": "premierdetail.stratford@gmail.com",
  "url": "https://premierdetailing.ca/contact",
  "priceRange": "$$",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "77 Nile St",
    "addressLocality": "Stratford",
    "addressRegion": "ON",
    "postalCode": "N5A 4C6",
    "addressCountry": "CA"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": "43.3700",
    "longitude": "-80.9821"
  },
  "openingHoursSpecification": [{
    "@type": "OpeningHoursSpecification",
    "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday","Saturday","Sunday"],
    "opens": "00:00",
    "closes": "23:59"
  }],
  "areaServed": [
    {"@type": "City", "name": "Stratford, ON"},
    {"@type": "City", "name": "St. Marys, ON"},
    {"@type": "City", "name": "Mitchell, ON"},
    {"@type": "City", "name": "Tavistock, ON"},
    {"@type": "City", "name": "Listowel, ON"},
    {"@type": "City", "name": "New Hamburg, ON"},
    {"@type": "AdministrativeArea", "name": "Perth County, ON"}
  ],
  "sameAs": [
    "https://www.facebook.com/premierdetailing",
    "https://www.instagram.com/premierdetailing",
    "https://www.tiktok.com/@premierdetailing"
  ]
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {"@type": "ListItem", "position": 1, "name": "Home", "item": "https://premierdetailing.ca/"},
    {"@type": "ListItem", "position": 2, "name": "Contact", "item": "https://premierdetailing.ca/contact"}
  ]
}
</script>

## Sections (in render order — stack order on mobile)

### Section 1 — Hero (DUPLICATE homepage Hero)
**Wix instruction:** Duplicate homepage Hero. Swap H1, subhead, background image.

- **Background:** [IMG: dark glossy paint texture, matching homepage hero style | alt: "Contact Premier Detailing Stratford Ontario" | filename: contact-hero-bg.webp | aspect: 16:9]
- **H1:** Contact Premier Detailing in Stratford, ON
- **Subhead:** Book online, call, or send us a personalized quote request. We'll get back to you fast and bring the detailing right to your driveway.
- **CTA Primary:** START YOUR QUOTE → `#quote-form` (anchor to form section on this page)
- **CTA Secondary:** CALL NOW → `tel:+15197781310`

### Section 2 — Bottom CTA Block + Quote Form (DUPLICATE homepage Bottom CTA + Form)
**Wix instruction:** Duplicate the homepage section from screenshot 2 — gold band Bottom CTA on top, then the dark "Submit This Form For a Personalized Quote!" form block underneath. Form fields below.

- **Gold-band heading:** Book Your Mobile Car Detailing Near Me in Stratford, ON Today
- **Gold-band body:** Ready to book the easiest detail of your life? Whether you're looking for an entire reset or just regular maintenance, we have a service for you. Stop wasting your time looking for detailing — schedule your service today and let us handle the rest!
- **CTA Primary (filled black):** BOOK ONLINE NOW → `[SQUARE_BOOKING_URL]`
- **CTA Secondary (outlined):** CALL NOW → `tel:+15197781310`
- **OR divider**
- **Form heading (white serif):** Submit This Form For a Personalized Quote!
- **Form (dark card) — fields:**
  - Full Name * (text — placeholder "John Doe")
  - Phone Number * (text with CA flag — placeholder "(555) 123-4567")
  - Year/Make/Model * (text — placeholder "2022 Ford F-150")
  - Vehicle Size * (select — options: Sedan / Coupe / Hatchback / Compact SUV / Mid-size SUV / Full-size SUV / Pickup Truck / Minivan / Other)
  - Service Address * (text — placeholder "123 Main St, Stratford")
  - **Exterior Services (check all that apply)** [checkbox group]
    - Exterior Detail (Wash, Clay, Seal)
    - Ceramic Coating
    - Paint Correction/Scratch Removal
    - Paint Enhancement Package
    - Engine Bay Detail
    - Glass Ceramic Sealant
    - Headlight Restoration
  - **Interior Services (check all that apply)** [checkbox group]
    - Interior Detail
    - Odor Removal
    - Interior Ceramic Coating
  - Notes/Specific Concerns (textarea — placeholder "Pet hair, stains, deep scratches, etc.")
- **Submit button (gold pill, full width):** Get My Quote
- **Form delivery:** Send submissions to `premierdetail.stratford@gmail.com` (Wix Forms → Settings → Email notifications)

### Section 3 — Contact Info Block (custom — duplicate any homepage card grid as the container)
**Wix instruction:** Reuse the dark-card grid styling from the 3-Card Service Grid as a 3-column info block. Replace card imagery with the icon-style entries below. If you prefer a simpler layout, lift the CONTACT column from the footer and enlarge.

- **H2:** Reach Us Direct
- **Card 1 — Phone:** (519) 778-1310  →  `tel:+15197781310`
- **Card 2 — Email:** premierdetail.stratford@gmail.com  →  `mailto:premierdetail.stratford@gmail.com`
- **Card 3 — Address:** 77 Nile St, Stratford, ON N5A 4C6  →  Google Maps link
- **Hours (below cards):** Open 24 hours — every day of the week. Mobile service runs by appointment.

### Section 4 — 3-Card Service Grid (DUPLICATE homepage Service Grid)
**Wix instruction:** Duplicate homepage 3-Card Service Grid as a "What we do" cross-link block. Each card links to its service page.

- **Card 1 — Auto Detailing**
  - Photo: homepage SUV/truck card photo
  - H3: Auto Detailing
  - Body: Our car detailing service in Stratford, ON soothes all your interior & exterior needs.
  - CTA: START YOUR QUOTE → `/auto-detailing`
- **Card 2 — Paint Correction**
  - Photo: homepage boat correction card photo
  - H3: Paint Correction
  - Body: 1–3 step paint corrections, scratch removal. Upgrade your paint before coating.
  - CTA: START YOUR QUOTE → `/paint-correction`
- **Card 3 — Ceramic Coating**
  - Photo: homepage dark glossy vehicle card photo
  - H3: Ceramic Coating
  - Body: Long term protection, extreme gloss, hydrophobic properties, much easier maintenance.
  - CTA: START YOUR QUOTE → `/ceramic-coating`

### Section 5 — Service Area Map Block (DUPLICATE homepage Map)
**Wix instruction:** Identical to homepage.

- **H2:** Serving Stratford, ON & surrounding communities
- **Left:** Embedded Google Map of Stratford
- **Right list:**
  - [Stratford, ON](/)
  - [St. Marys, ON](/mobile-detailing-st-marys)
  - [Mitchell, ON](/mobile-detailing-mitchell)
  - [Tavistock, ON](/mobile-detailing-tavistock)
  - [Listowel, ON](/mobile-detailing-listowel)
  - [New Hamburg, ON](/mobile-detailing-new-hamburg)
  - + more
- **CTA:** START YOUR QUOTE → `#quote-form`
- **Callout:** Travel is included within Stratford + 5 km. Outside that there's a travel fee based on round-trip distance. Anything past 30 km is case-by-case. Travel caps at 45 km. Start Your Quote to see if we can come to you.

## Internal Links to Place in Body Copy
- "auto detailing" → `/auto-detailing` (Hero subhead or info block)
- "paint correction" → `/paint-correction` (info block or form intro)
- "ceramic coating" → `/ceramic-coating` (info block or form intro)
- City links → in Map block

## Image Manifest
| Filename | Description | Alt text | Aspect |
|---|---|---|---|
| contact-hero-bg.webp | dark glossy paint texture (matches homepage hero look) | Contact Premier Detailing Stratford Ontario | 16:9 |

## Build Notes for Charlie
- The quote form is the **single most important conversion on the site** — test the submission end-to-end on mobile (380px) and confirm an email actually lands in `premierdetail.stratford@gmail.com` before publish.
- Add Wix anti-spam (CAPTCHA / honeypot) on the form.
- The Square BOOK ONLINE NOW URL is the alternative path for people who don't want a quote and just want to book a standard package. Confirm Square shows correct Stratford service area and pricing.
- "Open 24 hours, all days" is your stated business policy — verify against Google Business Profile so they match exactly (Google penalizes mismatch).
- Hero CTA Primary anchors to `#quote-form` — make sure the form block has the matching anchor ID in Wix.
- No FAQ or 3-Steps section on this page — Contact is a conversion page, not an education page.
