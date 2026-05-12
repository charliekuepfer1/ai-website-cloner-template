# Mobile Car Detailing in Mitchell, ON — Wix Build Spec
> Mirrors homepage design 1:1. Locally differentiated body copy — no template duplication.

## Build Decisions Auto-Made
- **Internal links:** All 3 service pages + homepage + Contact.
- **Local copy seeds (Q12):** intersection of Highway 8 and Highway 23, Ontario Rd, Huron Rd, dairy processing, automotive parts, pork production, historic agricultural service center, tight-knit rural community — woven into Why Choose Us body and FAQ.
- **Drive time:** 20 min from Stratford.
- **Testimonial (Q13):** none specific to Mitchell — reuse Stratford homepage testimonials.

## SEO Metadata
- **URL slug:** `/mobile-detailing-mitchell`
- **Title tag (≤60):** Mobile Car Detailing in Mitchell, ON | Premier Detailing
- **Meta description (140–160):** Mobile car detailing in Mitchell, ON. We come to your home or farm. Interior, exterior, paint correction, ceramic coating. Book online or call (519) 778-1310.
- **Primary keyword:** mobile car detailing Mitchell ON
- **Secondary keywords:** car detailing Mitchell ON, auto detailing near Mitchell, ceramic coating Mitchell, paint correction Mitchell, mobile detailer West Perth
- **H1:** Mobile Car Detailing in Mitchell, ON

## JSON-LD Schema
Paste into Wix → Page Settings → Advanced SEO → Custom Code (Head):

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "Premier Detailing",
  "telephone": "+1-519-778-1310",
  "email": "premierdetail.stratford@gmail.com",
  "url": "https://premierdetailing.ca/mobile-detailing-mitchell",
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
    "name": "Mitchell, ON",
    "containedInPlace": {"@type": "AdministrativeArea", "name": "Perth County, ON"}
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": "43.4699",
    "longitude": "-81.1972"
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
    {"@type": "ListItem", "position": 2, "name": "Mitchell", "item": "https://premierdetailing.ca/mobile-detailing-mitchell"}
  ]
}
</script>

## Sections (in render order — stack order on mobile)

### Section 1 — Hero (DUPLICATE homepage Hero)
**Wix instruction:** Duplicate homepage Hero. Swap H1, subhead, background.

- **Background:** [IMG: dark glossy paint texture matching homepage hero | alt: "Mobile car detailing in Mitchell Ontario" | filename: mitchell-hero-bg.webp | aspect: 16:9]
- **H1:** Mobile Car Detailing in Mitchell, ON
- **Subhead:** Premier Detailing brings full-service mobile detailing right to driveways across Mitchell — about 20 minutes from our Stratford base, just up Highway 8.
- **CTA Primary:** START YOUR QUOTE → `/contact`
- **CTA Secondary:** CALL NOW → `tel:+15197781310`

### Section 2 — Why Choose Us Split — Local Copy (DUPLICATE homepage Why Choose Us)
**Wix instruction:** Duplicate Why Choose Us. Swap kicker, heading, body, photo.

- **Kicker (gold):** SERVING MITCHELL
- **H2:** Detailing For West Perth's Hub
- **Body P1:** Mitchell sits where Highway 8 meets Highway 23 — a historic agricultural service center for the West Perth area. We're regularly out to Mitchell from Stratford, working driveways along Ontario Road, Huron Road, and the rural concessions outside town. Pickups, farm trucks, dairy fleet vehicles, family SUVs — same care, all on-site.
- **Body P2:** With dairy processing, pork production, and automotive parts industries based in and around Mitchell, working vehicles here pick up serious dirt — barn dust, manure, gravel-road grit, hay residue. A thorough [interior detail](/auto-detailing) does the heavy lifting; long-term [ceramic coating](/ceramic-coating) keeps exteriors sharp through the next harvest cycle.
- **CTA:** START YOUR QUOTE → `/contact`
- **Right-side photo:** [IMG: clean pickup or farm-truck on a rural driveway, post-detail | alt: "Mobile farm truck detailing in Mitchell ON" | filename: mitchell-rural-driveway.webp | aspect: 4:5]

### Section 3 — 3-Card Service Grid (DUPLICATE homepage Service Grid)
**Wix instruction:** Duplicate homepage 3-Card Service Grid.

- **Card 1 — Auto Detailing** → `/auto-detailing`
- **Card 2 — Paint Correction** → `/paint-correction`
- **Card 3 — Ceramic Coating** → `/ceramic-coating`

### Section 4 — Reviews Block (DUPLICATE homepage Reviews)
**Wix instruction:** Duplicate homepage Reviews. Reuse Stratford 3 testimonials.

- Kerry Melville / Patrice Pletsch / Bruce Frazer (full text identical to other pages)

### Section 5 — Service Area Map Block (DUPLICATE homepage Map)
**Wix instruction:** Duplicate. Swap embedded map to center on Mitchell, ON.

- **H2:** Serving Mitchell, ON & surrounding communities
- **Left:** Embedded Google Map centered on Mitchell, ON
- **Right list:**
  - [Mitchell, ON](/mobile-detailing-mitchell)
  - [Stratford, ON](/)
  - [St. Marys, ON](/mobile-detailing-st-marys)
  - [Tavistock, ON](/mobile-detailing-tavistock)
  - [Listowel, ON](/mobile-detailing-listowel)
  - [New Hamburg, ON](/mobile-detailing-new-hamburg)
  - + more
- **CTA:** START YOUR QUOTE → `/contact`
- **Callout:** Travel is included within Stratford + 5 km. Mitchell is approximately 20 minutes from our home base — a small travel fee may apply on the round-trip distance.

### Section 6 — Bottom CTA Block (DUPLICATE homepage Bottom CTA)
**Wix instruction:** Duplicate. **Swap city in headline.**

- **H2:** Book Your Mobile Car Detailing Near Me in Mitchell, ON Today
- **Body:** From in-town driveways near the Highway 8/23 intersection to farm and concession-road properties across West Perth, we'll bring the detailing to you. Schedule your service today and let us handle the rest!
- **CTAs:** BOOK ONLINE NOW (→ Square) + CALL NOW (→ tel)

### Section 7 — FAQ Accordion (DUPLICATE homepage FAQ)
**Wix instruction:** Duplicate FAQ. Replace with Mitchell-specific Q&As.

- **H2:** Mitchell Mobile Detailing FAQ's

  **Q: Do You Service Mitchell And The Surrounding West Perth Area?**
  A: Yes. Mitchell is one of our regular service areas — about 20 minutes from our Stratford base up Highway 8. We service in-town residential driveways, farm properties on the concessions, and businesses near the Highway 8/23 intersection.

  **Q: Can You Detail A Farm Truck Or Working Vehicle?**
  A: Absolutely — they're some of our favourite jobs. Mitchell-area farm trucks tend to be loaded with cab dust, mud, and field debris. We do a deep [interior detail](/auto-detailing) plus full exterior wash, and we'll happily clean wheel wells, undercarriage tar, and the rear box if needed.

  **Q: Do You Travel To Concession-Road Properties?**
  A: Yes. As long as we can park the truck safely beside the vehicle, we can detail on a gravel driveway, in front of a barn, or anywhere else on your property. We bring our own water and power.

  **Q: How Often Should A Mitchell Farm Vehicle Be Detailed?**
  A: For working farm vehicles we usually recommend twice a year — a spring deep clean after winter salt and slush, and a fall reset before harvest dust takes over. For family vehicles in town, every 4–6 months is the sweet spot.

  **Q: Does Ceramic Coating Help With Salt And Gravel Damage?**
  A: It helps a lot. [Ceramic coating](/ceramic-coating) makes contaminants slide off the paint instead of bonding to it, and it adds chemical and UV resistance. It won't stop a rock chip, but it makes salt and grime far easier to wash off and reduces long-term paint damage.

## Internal Links to Place in Body Copy
- "interior detail" / "auto detailing" → `/auto-detailing`
- "paint correction" → `/paint-correction`
- "ceramic coating" → `/ceramic-coating`
- "Start Your Quote" / "book online" → `/contact`
- "Stratford" → `/`

## Image Manifest
| Filename | Description | Alt text | Aspect |
|---|---|---|---|
| mitchell-hero-bg.webp | dark glossy paint texture | Mobile car detailing in Mitchell Ontario | 16:9 |
| mitchell-rural-driveway.webp | clean pickup truck on rural driveway in West Perth | Mobile farm truck detailing in Mitchell ON | 4:5 |

## Build Notes for Charlie
- If you've done any actual Mitchell-area job (especially a farm truck or pickup), use that photo for `mitchell-rural-driveway.webp`. Real-location proof is gold for city pages.
- The farm / working-vehicle angle is unique to Mitchell among the 5 city pages — keeps Google from flagging duplicate content.
- If a Mitchell customer leaves you a Google review, swap them into the Reviews block here.
