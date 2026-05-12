# Mobile Car Detailing in New Hamburg, ON — Wix Build Spec
> Mirrors homepage design 1:1. Locally differentiated body copy — no template duplication.

## Build Decisions Auto-Made
- **Internal links:** All 3 service pages + homepage + Contact.
- **Local copy seeds (Q12):** Peel Street, Huron Street, Nith River, Wilmot Township, food processing, manufacturing, growing professional services due to KW proximity, heritage buildings, 50ft waterwheel, rapid housing expansion, strong German/Mennonite cultural influence — woven into body and FAQ.
- **Drive time:** 25 min from Stratford.
- **Testimonial (Q13):** none specific to New Hamburg — reuse Stratford testimonials.
- **Note:** New Hamburg is in Wilmot Township, Region of Waterloo (not Perth County). Schema uses Waterloo Region accordingly.

## SEO Metadata
- **URL slug:** `/mobile-detailing-new-hamburg`
- **Title tag (≤60):** Mobile Car Detailing in New Hamburg, ON | Premier Detailing
- **Meta description (140–160):** Mobile car detailing in New Hamburg, ON. Heritage village on the Nith River, 25 min from Stratford. Interior, exterior, ceramic coating. Call (519) 778-1310.
- **Primary keyword:** mobile car detailing New Hamburg ON
- **Secondary keywords:** car detailing New Hamburg ON, auto detailing Wilmot Township, ceramic coating New Hamburg, paint correction New Hamburg, mobile detailer near Kitchener Waterloo
- **H1:** Mobile Car Detailing in New Hamburg, ON

## JSON-LD Schema
Paste into Wix → Page Settings → Advanced SEO → Custom Code (Head):

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "Premier Detailing",
  "telephone": "+1-519-778-1310",
  "email": "premierdetail.stratford@gmail.com",
  "url": "https://premierdetailing.ca/mobile-detailing-new-hamburg",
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
    "name": "New Hamburg, ON",
    "containedInPlace": {"@type": "AdministrativeArea", "name": "Region of Waterloo, ON"}
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": "43.3792",
    "longitude": "-80.7058"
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
    {"@type": "ListItem", "position": 2, "name": "New Hamburg", "item": "https://premierdetailing.ca/mobile-detailing-new-hamburg"}
  ]
}
</script>

## Sections (in render order — stack order on mobile)

### Section 1 — Hero (DUPLICATE homepage Hero)
**Wix instruction:** Duplicate homepage Hero. Swap H1, subhead, background.

- **Background:** [IMG: dark glossy paint texture matching homepage hero | alt: "Mobile car detailing in New Hamburg Ontario" | filename: new-hamburg-hero-bg.webp | aspect: 16:9]
- **H1:** Mobile Car Detailing in New Hamburg, ON
- **Subhead:** Premier Detailing brings full-service mobile detailing to driveways across New Hamburg — about 25 minutes from Stratford, along the Nith River in Wilmot Township.
- **CTA Primary:** START YOUR QUOTE → `/contact`
- **CTA Secondary:** CALL NOW → `tel:+15197781310`

### Section 2 — Why Choose Us Split — Local Copy (DUPLICATE homepage Why Choose Us)
**Wix instruction:** Duplicate Why Choose Us. Swap kicker, heading, body, photo.

- **Kicker (gold):** SERVING NEW HAMBURG
- **H2:** Detailing For Wilmot's Heritage Village
- **Body P1:** New Hamburg sits along the Nith River in Wilmot Township, about 25 minutes east of Stratford. The historic 50-foot waterwheel, heritage Peel and Huron Street architecture, and the new housing pushing out from the village core give us a great mix of customers — long-time locals and brand-new arrivals commuting to Kitchener-Waterloo. We come to all of them.
- **Body P2:** With food processing and manufacturing anchoring the local economy — plus a growing professional-services population thanks to KW proximity — New Hamburg vehicles see a real range of conditions. Daily KW commuter highway grime, salt-belt winters, and the dust kicked up by rapid construction in new neighbourhoods all wear paint down fast. A regular [auto detail](/auto-detailing) handles the maintenance; [ceramic coating](/ceramic-coating) is the long-term protection upgrade.
- **CTA:** START YOUR QUOTE → `/contact`
- **Right-side photo:** [IMG: clean vehicle on a New Hamburg driveway, ideally with heritage architecture or river-adjacent setting | alt: "Mobile car detailing on a New Hamburg driveway" | filename: new-hamburg-driveway.webp | aspect: 4:5]

### Section 3 — 3-Card Service Grid (DUPLICATE homepage Service Grid)
**Wix instruction:** Duplicate homepage 3-Card Service Grid.

- **Card 1 — Auto Detailing** → `/auto-detailing`
- **Card 2 — Paint Correction** → `/paint-correction`
- **Card 3 — Ceramic Coating** → `/ceramic-coating`

### Section 4 — Reviews Block (DUPLICATE homepage Reviews)
**Wix instruction:** Duplicate. Reuse Stratford 3 testimonials.

- Kerry Melville / Patrice Pletsch / Bruce Frazer (full text identical to other pages)

### Section 5 — Service Area Map Block (DUPLICATE homepage Map)
**Wix instruction:** Duplicate. Swap embedded map to center on New Hamburg, ON.

- **H2:** Serving New Hamburg, ON & surrounding communities
- **Left:** Embedded Google Map centered on New Hamburg, ON
- **Right list:**
  - [New Hamburg, ON](/mobile-detailing-new-hamburg)
  - [Stratford, ON](/)
  - [St. Marys, ON](/mobile-detailing-st-marys)
  - [Mitchell, ON](/mobile-detailing-mitchell)
  - [Tavistock, ON](/mobile-detailing-tavistock)
  - [Listowel, ON](/mobile-detailing-listowel)
  - + more
- **CTA:** START YOUR QUOTE → `/contact`
- **Callout:** Travel is included within Stratford + 5 km. New Hamburg is approximately 25 minutes from our home base — a small travel fee may apply on the round-trip distance.

### Section 6 — Bottom CTA Block (DUPLICATE homepage Bottom CTA)
**Wix instruction:** Duplicate. **Swap city in headline.**

- **H2:** Book Your Mobile Car Detailing Near Me in New Hamburg, ON Today
- **Body:** From the Nith River heritage core to the new subdivisions expanding around the village, we'll come to your New Hamburg driveway. Schedule your service today and let us handle the rest!
- **CTAs:** BOOK ONLINE NOW (→ Square) + CALL NOW (→ tel)

### Section 7 — FAQ Accordion (DUPLICATE homepage FAQ)
**Wix instruction:** Duplicate FAQ. Replace with New Hamburg-specific Q&As.

- **H2:** New Hamburg Mobile Detailing FAQ's

  **Q: Do You Service New Hamburg And Wilmot Township?**
  A: Yes. New Hamburg is one of our regular service areas — about 25 minutes east of Stratford. We come directly to your driveway whether you're in the heritage village core, the new subdivisions, or out on the township concession roads.

  **Q: How Long Is The Drive From Stratford?**
  A: Approximately 25 minutes via Highway 7/8. A small travel fee applies on the round-trip distance; we quote it upfront with your booking.

  **Q: Do You Service KW Commuters Who Live In New Hamburg?**
  A: Absolutely. A lot of our New Hamburg customers commute to Kitchener-Waterloo daily and don't have time to drop their vehicle off at a shop. Mobile detailing solves that — we show up at your home, your workplace, or at the GO/transit lot.

  **Q: Will Ceramic Coating Help With KW Highway Commuter Grime?**
  A: Yes — significantly. [Ceramic coating](/ceramic-coating) creates a hydrophobic, chemical-resistant layer that makes daily highway grime far easier to wash off, reduces salt damage, and adds long-term gloss. For high-commute vehicles it's one of the best protection upgrades you can do.

  **Q: What Services Are Most Popular With New Hamburg Customers?**
  A: Full [auto detailing](/auto-detailing) is the most common booking, followed by [ceramic coating](/ceramic-coating) on newer commuter vehicles. We also see growing interest in [paint correction](/paint-correction) for owners of vehicles 3+ years old looking to restore depth and gloss.

## Internal Links to Place in Body Copy
- "auto detail" / "auto detailing" → `/auto-detailing`
- "paint correction" → `/paint-correction`
- "ceramic coating" → `/ceramic-coating`
- "Start Your Quote" / "book online" → `/contact`
- "Stratford" → `/`

## Image Manifest
| Filename | Description | Alt text | Aspect |
|---|---|---|---|
| new-hamburg-hero-bg.webp | dark glossy paint texture | Mobile car detailing in New Hamburg Ontario | 16:9 |
| new-hamburg-driveway.webp | clean vehicle on New Hamburg driveway, heritage/river setting if available | Mobile car detailing on a New Hamburg driveway | 4:5 |

## Build Notes for Charlie
- New Hamburg is in **Wilmot Township, Region of Waterloo** — NOT Perth County. Schema reflects that. If you'd rather frame it as "near Perth County" we can adjust copy, but the schema must be accurate per Google's local algo.
- The KW-commuter angle is unique to New Hamburg among the 5 city pages — leverage it.
- Heritage waterwheel + new subdivisions = a real "growth + legacy" framing that's authentic and Google-friendly.
- If a New Hamburg customer leaves you a Google review, swap them into the Reviews block here.
