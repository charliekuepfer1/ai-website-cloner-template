# Mobile Car Detailing in Tavistock, ON — Wix Build Spec
> Mirrors homepage design 1:1. Locally differentiated body copy — no template duplication.

## Build Decisions Auto-Made
- **Internal links:** All 3 service pages + homepage + Contact.
- **Local copy seeds (Q12):** Woodstock St, Hope St, border of Perth and Oxford counties, agriculture, dairy farming, small-scale manufacturing, residential-heavy village, strong Mennonite heritage, community sports — woven into body and FAQ.
- **Drive time:** 15 min from Stratford (closest city in the 5-city list).
- **Testimonial (Q13):** none specific to Tavistock — reuse Stratford testimonials.

## SEO Metadata
- **URL slug:** `/mobile-detailing-tavistock`
- **Title tag (≤60):** Mobile Car Detailing in Tavistock, ON | Premier Detailing
- **Meta description (140–160):** Mobile car detailing in Tavistock, ON. Just 15 minutes from Stratford. Interior, exterior, paint correction, ceramic coating. Book online or call (519) 778-1310.
- **Primary keyword:** mobile car detailing Tavistock ON
- **Secondary keywords:** car detailing Tavistock ON, auto detailing near Tavistock, ceramic coating Tavistock, paint correction Tavistock, mobile detailer East Perth
- **H1:** Mobile Car Detailing in Tavistock, ON

## JSON-LD Schema
Paste into Wix → Page Settings → Advanced SEO → Custom Code (Head):

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "Premier Detailing",
  "telephone": "+1-519-778-1310",
  "email": "premierdetail.stratford@gmail.com",
  "url": "https://premierdetailing.ca/mobile-detailing-tavistock",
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
    "name": "Tavistock, ON",
    "containedInPlace": {"@type": "AdministrativeArea", "name": "Oxford County, ON"}
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": "43.3199",
    "longitude": "-80.8311"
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
    {"@type": "ListItem", "position": 2, "name": "Tavistock", "item": "https://premierdetailing.ca/mobile-detailing-tavistock"}
  ]
}
</script>

## Sections (in render order — stack order on mobile)

### Section 1 — Hero (DUPLICATE homepage Hero)
**Wix instruction:** Duplicate homepage Hero. Swap H1, subhead, background.

- **Background:** [IMG: dark glossy paint texture matching homepage hero | alt: "Mobile car detailing in Tavistock Ontario" | filename: tavistock-hero-bg.webp | aspect: 16:9]
- **H1:** Mobile Car Detailing in Tavistock, ON
- **Subhead:** Premier Detailing brings full-service mobile detailing to Tavistock driveways — just 15 minutes from Stratford, right on the Perth/Oxford county line.
- **CTA Primary:** START YOUR QUOTE → `/contact`
- **CTA Secondary:** CALL NOW → `tel:+15197781310`

### Section 2 — Why Choose Us Split — Local Copy (DUPLICATE homepage Why Choose Us)
**Wix instruction:** Duplicate Why Choose Us. Swap kicker, heading, body, photo.

- **Kicker (gold):** SERVING TAVISTOCK
- **H2:** Detailing For The Perth/Oxford Line
- **Body P1:** Tavistock is one of our shortest drives — about 15 minutes east of Stratford, sitting right on the Perth and Oxford county border. We regularly work Tavistock driveways along Woodstock Street, Hope Street, and the residential pockets running through the village. Quiet streets, family vehicles, and lots of well-loved trucks.
- **Body P2:** Tavistock's mix of agriculture, dairy farming, and small-scale manufacturing keeps a lot of working vehicles on the road. Combined with the village's strong Mennonite heritage and community-sport culture, we see everything from family minivans pulling kids to hockey to working dual-rear-wheel pickups. A regular [auto detail](/auto-detailing) or a long-term [ceramic coating](/ceramic-coating) keeps either one looking sharp.
- **CTA:** START YOUR QUOTE → `/contact`
- **Right-side photo:** [IMG: clean vehicle on a quiet village street or driveway | alt: "Mobile car detailing on a Tavistock village driveway" | filename: tavistock-village-driveway.webp | aspect: 4:5]

### Section 3 — 3-Card Service Grid (DUPLICATE homepage Service Grid)
**Wix instruction:** Duplicate homepage 3-Card Service Grid.

- **Card 1 — Auto Detailing** → `/auto-detailing`
- **Card 2 — Paint Correction** → `/paint-correction`
- **Card 3 — Ceramic Coating** → `/ceramic-coating`

### Section 4 — Reviews Block (DUPLICATE homepage Reviews)
**Wix instruction:** Duplicate. Reuse Stratford 3 testimonials.

- Kerry Melville / Patrice Pletsch / Bruce Frazer (full text identical to other pages)

### Section 5 — Service Area Map Block (DUPLICATE homepage Map)
**Wix instruction:** Duplicate. Swap embedded map to center on Tavistock, ON.

- **H2:** Serving Tavistock, ON & surrounding communities
- **Left:** Embedded Google Map centered on Tavistock, ON
- **Right list:**
  - [Tavistock, ON](/mobile-detailing-tavistock)
  - [Stratford, ON](/)
  - [St. Marys, ON](/mobile-detailing-st-marys)
  - [Mitchell, ON](/mobile-detailing-mitchell)
  - [Listowel, ON](/mobile-detailing-listowel)
  - [New Hamburg, ON](/mobile-detailing-new-hamburg)
  - + more
- **CTA:** START YOUR QUOTE → `/contact`
- **Callout:** Travel is included within Stratford + 5 km. Tavistock is approximately 15 minutes from our home base — a small travel fee may apply on the round-trip distance.

### Section 6 — Bottom CTA Block (DUPLICATE homepage Bottom CTA)
**Wix instruction:** Duplicate. **Swap city in headline.**

- **H2:** Book Your Mobile Car Detailing Near Me in Tavistock, ON Today
- **Body:** Just 15 minutes from Stratford and right on the Perth/Oxford line — we'll come to your Tavistock driveway. Schedule your service today and let us handle the rest!
- **CTAs:** BOOK ONLINE NOW (→ Square) + CALL NOW (→ tel)

### Section 7 — FAQ Accordion (DUPLICATE homepage FAQ)
**Wix instruction:** Duplicate FAQ. Replace with Tavistock-specific Q&As.

- **H2:** Tavistock Mobile Detailing FAQ's

  **Q: Do You Service Tavistock?**
  A: Yes. Tavistock is one of our closest service areas — about 15 minutes east of Stratford, right on the Perth/Oxford county line. We come directly to your driveway on Woodstock Street, Hope Street, or anywhere else in the village.

  **Q: How Long Is The Drive From Stratford To Tavistock?**
  A: Roughly 15 minutes. Of all the regional service areas we cover, Tavistock is among the quickest. Travel fees are minimal compared to longer-distance jobs.

  **Q: Can You Detail At My Workplace In Tavistock?**
  A: Yes — if you work at any of the small-manufacturing or agricultural businesses around Tavistock, we can come to the workplace lot and detail your vehicle while you're inside. Many of our customers do exactly this.

  **Q: Do You Handle Family Minivans, Trucks, And Larger Vehicles?**
  A: All of the above. We've detailed everything from compact sedans to lifted pickups to dual-rear-wheel work trucks. Pricing scales with size — we quote upfront before booking.

  **Q: What's The Best Service For A Tavistock Family Vehicle?**
  A: For a family vehicle that sees daily use — kids, pets, groceries, sports gear — a full [interior + exterior detail](/auto-detailing) every 4–6 months is the sweet spot. If you want to lock in long-term protection, [paint correction](/paint-correction) followed by [ceramic coating](/ceramic-coating) is the upgrade path.

## Internal Links to Place in Body Copy
- "interior + exterior detail" / "auto detail" → `/auto-detailing`
- "paint correction" → `/paint-correction`
- "ceramic coating" → `/ceramic-coating`
- "Start Your Quote" / "book online" → `/contact`
- "Stratford" → `/`

## Image Manifest
| Filename | Description | Alt text | Aspect |
|---|---|---|---|
| tavistock-hero-bg.webp | dark glossy paint texture | Mobile car detailing in Tavistock Ontario | 16:9 |
| tavistock-village-driveway.webp | clean vehicle on quiet village driveway | Mobile car detailing on a Tavistock village driveway | 4:5 |

## Build Notes for Charlie
- Tavistock straddles Perth and Oxford counties — schema lists Oxford County since the village itself is technically in Oxford (East Zorra-Tavistock Township). If you'd rather list Perth, swap `Oxford County, ON` for `Perth County, ON` in the schema.
- The "village" framing distinguishes this page from St. Marys (town) and Listowel (regional hub). Keeps content uniquely shaped.
- If a Tavistock customer leaves you a Google review, swap them into the Reviews block here.
