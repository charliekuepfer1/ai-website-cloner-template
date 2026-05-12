# Mobile Car Detailing in Listowel, ON — Wix Build Spec
> Mirrors homepage design 1:1. Locally differentiated body copy — no template duplication. **City-specific testimonial placed in Reviews block.**

## Build Decisions Auto-Made
- **Internal links:** All 3 service pages + homepage + Contact.
- **Local copy seeds (Q12):** Main Street (Hwy 86), Wallace Avenue, central hub for Municipality of North Perth, retail, healthcare, large-scale agriculture, regional commerce, fastest-growing community in Perth County, urban-rural blend — woven into Why Choose Us body and FAQ.
- **Drive time:** 45 min from Stratford (longest in the 5-city list — flagged honestly in Hero + FAQ).
- **Testimonial (Q13):** **Scott Cherrey, Listowel ON, 2025** — placed in Reviews block here.

## SEO Metadata
- **URL slug:** `/mobile-detailing-listowel`
- **Title tag (≤60):** Mobile Car Detailing in Listowel, ON | Premier Detailing
- **Meta description (140–160):** Mobile car detailing in Listowel, ON. North Perth's fastest-growing community. Interior, exterior, paint correction, ceramic coating. Call (519) 778-1310.
- **Primary keyword:** mobile car detailing Listowel ON
- **Secondary keywords:** car detailing Listowel ON, auto detailing North Perth, ceramic coating Listowel, paint correction Listowel, mobile detailer Listowel Ontario
- **H1:** Mobile Car Detailing in Listowel, ON

## JSON-LD Schema
Paste into Wix → Page Settings → Advanced SEO → Custom Code (Head):

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "Premier Detailing",
  "telephone": "+1-519-778-1310",
  "email": "premierdetail.stratford@gmail.com",
  "url": "https://premierdetailing.ca/mobile-detailing-listowel",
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
    "name": "Listowel, ON",
    "containedInPlace": {"@type": "AdministrativeArea", "name": "Perth County, ON"}
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": "43.7378",
    "longitude": "-80.9533"
  },
  "openingHoursSpecification": [{
    "@type": "OpeningHoursSpecification",
    "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday","Saturday","Sunday"],
    "opens": "00:00",
    "closes": "23:59"
  }],
  "review": [{
    "@type": "Review",
    "author": {"@type": "Person", "name": "Scott Cherrey"},
    "reviewRating": {"@type": "Rating", "ratingValue": "5", "bestRating": "5"},
    "datePublished": "2025-01-01",
    "reviewBody": "Hands down best cleaning job I've had done. Did amazing on my show truck and my old man's classic car, highly recommend these guys for any and all detail jobs."
  }]
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {"@type": "ListItem", "position": 1, "name": "Home", "item": "https://premierdetailing.ca/"},
    {"@type": "ListItem", "position": 2, "name": "Listowel", "item": "https://premierdetailing.ca/mobile-detailing-listowel"}
  ]
}
</script>

## Sections (in render order — stack order on mobile)

### Section 1 — Hero (DUPLICATE homepage Hero)
**Wix instruction:** Duplicate homepage Hero. Swap H1, subhead, background.

- **Background:** [IMG: dark glossy paint texture matching homepage hero | alt: "Mobile car detailing in Listowel Ontario" | filename: listowel-hero-bg.webp | aspect: 16:9]
- **H1:** Mobile Car Detailing in Listowel, ON
- **Subhead:** Premier Detailing brings full-service mobile detailing right to driveways across Listowel — about 45 minutes north of Stratford in North Perth's fastest-growing hub.
- **CTA Primary:** START YOUR QUOTE → `/contact`
- **CTA Secondary:** CALL NOW → `tel:+15197781310`

### Section 2 — Why Choose Us Split — Local Copy (DUPLICATE homepage Why Choose Us)
**Wix instruction:** Duplicate Why Choose Us. Swap kicker, heading, body, photo.

- **Kicker (gold):** SERVING LISTOWEL
- **H2:** Detailing For North Perth's Growing Hub
- **Body P1:** Listowel is the central hub of the Municipality of North Perth — about 45 minutes north of Stratford up Highway 23. Main Street (Highway 86) and Wallace Avenue form the spine of the community, and the area is the fastest-growing in Perth County. We make the run regularly: residential driveways, dealership lots, healthcare and retail employee parking — wherever your vehicle lives.
- **Body P2:** With retail, healthcare, and large-scale agriculture all pulling vehicles through Listowel daily, drivers here see a unique urban-rural mix of wear: commuter highway grime in the morning, gravel-road dust in the afternoon, salt and slush all winter. A regular [auto detail](/auto-detailing) is the baseline; pair with [paint correction](/paint-correction) and [ceramic coating](/ceramic-coating) for vehicles you want to keep showroom-clean year after year.
- **CTA:** START YOUR QUOTE → `/contact`
- **Right-side photo:** [IMG: show truck or classic car post-detail, ideally in a Listowel-area driveway (Scott Cherrey's job if you have those photos) | alt: "Mobile car detailing show truck in Listowel ON" | filename: listowel-show-truck.webp | aspect: 4:5]

### Section 3 — 3-Card Service Grid (DUPLICATE homepage Service Grid)
**Wix instruction:** Duplicate homepage 3-Card Service Grid.

- **Card 1 — Auto Detailing** → `/auto-detailing`
- **Card 2 — Paint Correction** → `/paint-correction`
- **Card 3 — Ceramic Coating** → `/ceramic-coating`

### Section 4 — Reviews Block (DUPLICATE homepage Reviews) — Listowel customer first
**Wix instruction:** Duplicate Reviews. **Replace Card 1 with Scott Cherrey (Listowel).** Keep two Stratford testimonials as Cards 2 and 3.

- **H2:** Reviews
- **Subtitle:** What real Listowel and Perth County customers say
- **Card 1:** Scott Cherrey  |  Listowel, ON  |  2025  |  ★★★★★
  - *Hands down best cleaning job I've had done. Did amazing on my show truck and my old man's classic car, highly recommend these guys for any and all detail jobs.*
- **Card 2:** Kerry Melville  |  Stratford, ON  |  2025  |  ★★★★★
  - *Premier Detailing Stratford did an amazing job on my hardworking minivan. It looks fresh and clean again — like a whole new vehicle. Best part? I didn't even have to leave my house. The mobile service is super convenient, and the attention to detail really shows. Highly recommend! Thank you so much.*
- **Card 3:** Bruce Frazer  |  Stratford, ON  |  2023  |  ★★★★★
  - *On time, priced right, personable guys, fabulous job. Having them back for our other car.*

### Section 5 — Service Area Map Block (DUPLICATE homepage Map)
**Wix instruction:** Duplicate. Swap embedded map to center on Listowel, ON.

- **H2:** Serving Listowel, ON & surrounding communities
- **Left:** Embedded Google Map centered on Listowel, ON
- **Right list:**
  - [Listowel, ON](/mobile-detailing-listowel)
  - [Stratford, ON](/)
  - [St. Marys, ON](/mobile-detailing-st-marys)
  - [Mitchell, ON](/mobile-detailing-mitchell)
  - [Tavistock, ON](/mobile-detailing-tavistock)
  - [New Hamburg, ON](/mobile-detailing-new-hamburg)
  - + more
- **CTA:** START YOUR QUOTE → `/contact`
- **Callout:** Travel is included within Stratford + 5 km. Listowel is approximately 45 minutes from our home base — past 30 km is case-by-case, and we travel out to Listowel regularly. Start Your Quote to confirm the round-trip fee.

### Section 6 — Bottom CTA Block (DUPLICATE homepage Bottom CTA)
**Wix instruction:** Duplicate. **Swap city in headline.**

- **H2:** Book Your Mobile Car Detailing Near Me in Listowel, ON Today
- **Body:** From Main Street to the concession roads outside North Perth, we'll bring the detailing to your Listowel driveway. Schedule your service today and let us handle the rest!
- **CTAs:** BOOK ONLINE NOW (→ Square) + CALL NOW (→ tel)

### Section 7 — FAQ Accordion (DUPLICATE homepage FAQ)
**Wix instruction:** Duplicate FAQ. Replace with Listowel-specific Q&As.

- **H2:** Listowel Mobile Detailing FAQ's

  **Q: Do You Service Listowel?**
  A: Yes. Listowel is one of our regular long-distance service areas — about 45 minutes from our Stratford base up Highway 23. We come directly to your driveway whether you're on Main Street, Wallace Avenue, or out on the concessions around North Perth.

  **Q: Is The Drive From Stratford To Listowel A Problem?**
  A: Not for us. We make the run regularly for Listowel customers — Scott Cherrey's show truck and his father's classic car were a great example. We do charge a travel fee for the longer round-trip; we'll quote it upfront before booking.

  **Q: Do You Detail Show Trucks And Classic Cars?**
  A: Yes — they're some of our most rewarding jobs. Show vehicles and classics typically get the full treatment: deep interior, multi-step [paint correction](/paint-correction), and [ceramic coating](/ceramic-coating) to lock in the finish. We're careful with single-stage paint, vintage trim, and original detailing.

  **Q: Can You Do A Group Job If Multiple Listowel Customers Book Together?**
  A: Yes — and we encourage it. If you and a neighbour or friend in Listowel both book on the same day, the round-trip travel cost gets shared, lowering the per-vehicle fee for both of you. Just mention it on your Start Your Quote form.

  **Q: What Services Are Most Popular With Listowel Customers?**
  A: A full [interior + exterior auto detail](/auto-detailing) is the most-booked. Show-vehicle owners and folks with newer trucks frequently add [paint correction](/paint-correction) and [ceramic coating](/ceramic-coating) for long-term protection against North Perth's combination of highway driving, gravel-road dust, and salt-belt winters.

## Internal Links to Place in Body Copy
- "interior + exterior auto detail" / "auto detail" → `/auto-detailing`
- "paint correction" → `/paint-correction`
- "ceramic coating" → `/ceramic-coating`
- "Start Your Quote" / "book online" → `/contact`
- "Stratford" → `/`

## Image Manifest
| Filename | Description | Alt text | Aspect |
|---|---|---|---|
| listowel-hero-bg.webp | dark glossy paint texture | Mobile car detailing in Listowel Ontario | 16:9 |
| listowel-show-truck.webp | show truck or classic car post-detail (Scott Cherrey's job if available) | Mobile car detailing show truck in Listowel ON | 4:5 |

## Build Notes for Charlie
- **Scott Cherrey testimonial is the highest-value content on this page** — it's a real, named, city-specific 5-star review. Keep it as Card 1 in Reviews block.
- If you have actual photos from Scott's show truck or his father's classic car job, use one for `listowel-show-truck.webp`. That alone makes this page Google-credible as a real Listowel service area.
- The "group job in Listowel = shared travel fee" angle in FAQ Q4 is a soft growth lever — encourages referrals from one customer to another in the same town. If pricing isn't structured to support this, remove that FAQ entry before publish.
- Travel callout on this page is honest: 45 min, past 30 km is case-by-case. Setting expectations matters more than hiding distance.
