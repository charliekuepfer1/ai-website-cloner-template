# Mobile Car Detailing in St. Marys, ON — Wix Build Spec
> Mirrors homepage design 1:1. Locally differentiated body copy — no template duplication.

## Build Decisions Auto-Made
- **Internal links:** All 3 service pages + homepage + Contact (city page rule per spec).
- **Local copy seeds (Q12):** Stonetown nickname, Queen St / Water St / Emily St, Grand Trunk Trail, Thames River corridor, limestone quarrying, milling, agriculture-related manufacturing, Baseball Hall of Fame, largest outdoor freshwater pool in Canada — woven into Why Choose Us body and FAQ to give Google clear local signals.
- **Drive time:** 20 min from Stratford.
- **Testimonial (Q13):** none specific to St. Marys — reuse 3 homepage Stratford testimonials.

## SEO Metadata
- **URL slug:** `/mobile-detailing-st-marys`
- **Title tag (≤60):** Mobile Car Detailing in St. Marys, ON | Premier Detailing
- **Meta description (140–160):** Mobile car detailing in St. Marys, ON. We come to your driveway in the Stonetown. Interior, exterior, paint correction, ceramic coating. Call (519) 778-1310.
- **Primary keyword:** mobile car detailing St. Marys ON
- **Secondary keywords:** car detailing St. Marys, auto detailing near St. Marys ON, ceramic coating St. Marys, paint correction St. Marys, mobile detailer Stonetown
- **H1:** Mobile Car Detailing in St. Marys, ON

## JSON-LD Schema
Paste into Wix → Page Settings → Advanced SEO → Custom Code (Head):

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "Premier Detailing",
  "telephone": "+1-519-778-1310",
  "email": "premierdetail.stratford@gmail.com",
  "url": "https://premierdetailing.ca/mobile-detailing-st-marys",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "77 Nile St",
    "addressLocality": "Stratford",
    "addressRegion": "ON",
    "postalCode": "N5A 4C6",
    "addressCountry": "CA"
  },
  "areaServed": {
    "@type": "City",
    "name": "St. Marys, ON",
    "containedInPlace": {"@type": "AdministrativeArea", "name": "Perth County, ON"}
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": "43.2589",
    "longitude": "-81.1413"
  },
  "openingHoursSpecification": [{
    "@type": "OpeningHoursSpecification",
    "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday","Saturday","Sunday"],
    "opens": "00:00",
    "closes": "23:59"
  }]
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {"@type": "ListItem", "position": 1, "name": "Home", "item": "https://premierdetailing.ca/"},
    {"@type": "ListItem", "position": 2, "name": "Service Areas", "item": "https://premierdetailing.ca/mobile-detailing-st-marys"},
    {"@type": "ListItem", "position": 3, "name": "St. Marys", "item": "https://premierdetailing.ca/mobile-detailing-st-marys"}
  ]
}
</script>

## Sections (in render order — stack order on mobile)

### Section 1 — Hero (DUPLICATE homepage Hero)
**Wix instruction:** Duplicate homepage Hero. Swap H1, subhead, background.

- **Background:** [IMG: dark glossy paint texture matching homepage hero | alt: "Mobile car detailing in St. Marys Ontario" | filename: st-marys-hero-bg.webp | aspect: 16:9]
- **H1:** Mobile Car Detailing in St. Marys, ON
- **Subhead:** Premier Detailing brings full-service mobile car detailing to driveways across the Stonetown — about 20 minutes from our Stratford home base.
- **CTA Primary:** START YOUR QUOTE → `/contact`
- **CTA Secondary:** CALL NOW → `tel:+15197781310`

### Section 2 — Why Choose Us Split — Local Copy (DUPLICATE homepage Why Choose Us)
**Wix instruction:** Duplicate Why Choose Us. Swap kicker, heading, body, photo.

- **Kicker (gold):** SERVING ST. MARYS
- **H2:** Detailing For The Stonetown
- **Body P1:** St. Marys is one of our closest service areas — roughly 20 minutes from Stratford down the Thames River corridor. We regularly run mobile detailing jobs along Queen Street, Water Street, Emily Street, and out toward the Grand Trunk Trail. Limestone heritage, working trucks, family cars, and weekend show vehicles all get the same on-site treatment at your driveway.
- **Body P2:** The mix of milling, limestone quarrying, and agriculture-related industry in and around St. Marys means a lot of vehicles here pick up dust, grit, and salt that road grime alone doesn't explain. A proper [auto detail](/auto-detailing) — and where the paint is suffering, [paint correction](/paint-correction) followed by [ceramic coating](/ceramic-coating) — keeps Stonetown vehicles looking sharp through every season.
- **CTA:** START YOUR QUOTE → `/contact`
- **Right-side photo:** [IMG: clean vehicle in a small-town residential setting, ideally with limestone or older-Ontario architecture in background | alt: "Mobile car detailing on a residential driveway in St. Marys ON" | filename: st-marys-driveway-detail.webp | aspect: 4:5]

### Section 3 — 3-Card Service Grid (DUPLICATE homepage Service Grid)
**Wix instruction:** Duplicate homepage 3-Card Service Grid. Identical to homepage.

- **Card 1 — Auto Detailing** → `/auto-detailing`
  - "Our car detailing service in Stratford and St. Marys soothes all your interior & exterior needs."
- **Card 2 — Paint Correction** → `/paint-correction`
  - "1–3 step paint corrections, scratch removal. Upgrade your paint before coating."
- **Card 3 — Ceramic Coating** → `/ceramic-coating`
  - "Long term protection, extreme gloss, hydrophobic properties, much easier maintenance."

### Section 4 — Reviews Block (DUPLICATE homepage Reviews)
**Wix instruction:** Duplicate homepage Reviews. Reuse Stratford 3 testimonials (no St. Marys-specific testimonial supplied).

- **H2:** Reviews
- **Subtitle:** What real customers across Stratford and Perth County say
- Kerry Melville / Patrice Pletsch / Bruce Frazer (full text identical to other pages)

### Section 5 — Service Area Map Block (DUPLICATE homepage Map)
**Wix instruction:** Duplicate. Swap the embedded map to center on St. Marys, ON (Wix → Google Maps element → change address to "St. Marys, ON").

- **H2:** Serving St. Marys, ON & surrounding communities
- **Left:** Embedded Google Map centered on St. Marys, ON
- **Right list:**
  - [St. Marys, ON](/mobile-detailing-st-marys)
  - [Stratford, ON](/)
  - [Mitchell, ON](/mobile-detailing-mitchell)
  - [Tavistock, ON](/mobile-detailing-tavistock)
  - [Listowel, ON](/mobile-detailing-listowel)
  - [New Hamburg, ON](/mobile-detailing-new-hamburg)
  - + more
- **CTA:** START YOUR QUOTE → `/contact`
- **Callout:** Travel is included within Stratford + 5 km. St. Marys is approximately 20 minutes from our home base — a small travel fee may apply on the round-trip distance. Start Your Quote to confirm.

### Section 6 — Bottom CTA Block (DUPLICATE homepage Bottom CTA)
**Wix instruction:** Duplicate homepage Bottom CTA. **Swap city in headline.**

- **H2:** Book Your Mobile Car Detailing Near Me in St. Marys, ON Today
- **Body:** Whether you're near the Thames River, the Baseball Hall of Fame, or anywhere else in the Stonetown, we'll come to your driveway. Schedule your service today and let us handle the rest!
- **CTAs:** BOOK ONLINE NOW (→ Square) + CALL NOW (→ tel)

### Section 7 — FAQ Accordion (DUPLICATE homepage FAQ)
**Wix instruction:** Duplicate FAQ accordion. Replace homepage Q&As with these St. Marys-specific Q&As.

- **H2:** St. Marys Mobile Detailing FAQ's

  **Q: Do You Service St. Marys?**
  A: Yes. St. Marys is one of our regular service areas — about 20 minutes from our Stratford base via Perth Line 36 / Highway 7. We come right to your driveway whether you're near downtown, along the Grand Trunk Trail, or anywhere else in the Stonetown.

  **Q: How Long Does It Take To Get To Me In St. Marys?**
  A: Travel from Stratford to St. Marys is approximately 20 minutes one way. We book travel time into the appointment so you get the full detailing window on-site — no rushed jobs.

  **Q: Do You Charge Extra For Travel To St. Marys?**
  A: A modest travel fee applies based on round-trip distance once you're outside Stratford + 5 km. We're transparent about it on every quote — Start Your Quote and you'll see the exact total before booking.

  **Q: Can You Detail My Vehicle Without Access To My Driveway?**
  A: Yes. We work in driveways, parking lots, and workplace lots throughout St. Marys. We bring our own water, power, and equipment. If you've got covered space (a carport or garage) that's a bonus for ceramic coating jobs but not required for standard detailing.

  **Q: What Services Are Most Popular With St. Marys Customers?**
  A: Full [auto detailing](/auto-detailing) is the most popular — limestone dust, road salt, and gravel-road kickup are common around St. Marys, and a regular detail keeps that in check. Show-vehicle owners and folks keeping classic cars also book [paint correction](/paint-correction) and [ceramic coating](/ceramic-coating) for long-term protection.

## Internal Links to Place in Body Copy
- "auto detail" / "auto detailing" → `/auto-detailing`
- "paint correction" → `/paint-correction`
- "ceramic coating" → `/ceramic-coating`
- "Start Your Quote" / "book online" → `/contact`
- "Stratford" → `/`
- Other city anchors → in Map block list

## Image Manifest
| Filename | Description | Alt text | Aspect |
|---|---|---|---|
| st-marys-hero-bg.webp | dark glossy paint texture | Mobile car detailing in St. Marys Ontario | 16:9 |
| st-marys-driveway-detail.webp | clean vehicle on residential driveway, small-town setting | Mobile car detailing on a residential driveway in St. Marys ON | 4:5 |

## Build Notes for Charlie
- If you have any photo from an actual St. Marys job in your Google Photos, use it for `st-marys-driveway-detail.webp`. Even a wide-angle that includes a hint of limestone architecture is worth gold for local SEO.
- This page's body copy is **uniquely written for St. Marys** — never copy-paste it onto Mitchell, Tavistock, Listowel, or New Hamburg pages. Google's local algo demotes doorway pages with templated content across cities.
- If a St. Marys customer leaves you a Google review later, swap them into the Reviews block on this page (replace Bruce Frazer's slot) so we have a city-specific testimonial.
