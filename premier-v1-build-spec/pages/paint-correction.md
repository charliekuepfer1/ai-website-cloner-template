# Paint Correction — Wix Build Spec
> Mirrors homepage design 1:1. Duplicate referenced homepage sections in Wix and paste the content below.

## Build Decisions Auto-Made
- **Internal links (Q2):** Auto Detailing + Ceramic Coating + Contact (paint correction is the natural mid-step between detail and ceramic).
- **Service-specific FAQ (Q9 / Q10):** unique FAQ drafted below — homepage FAQs do NOT carry over to this page per Charlie's instruction.
- **BOOK ONLINE destination (Q4):** Square external booking, sitewide button.
- **Pricing:** not invented. `[PRICING: TBD — flag for Charlie]` slot reserved if needed in v2.

## SEO Metadata
- **URL slug:** `/paint-correction`
- **Title tag (≤60):** Paint Correction in Stratford, ON | Premier Detailing
- **Meta description (140–160):** Professional 1–3 step paint correction in Stratford, ON. Remove swirls, scratches, and oxidation before ceramic coating. Book online or call (519) 778-1310.
- **Primary keyword:** paint correction Stratford ON
- **Secondary keywords:** paint correction Perth County, scratch removal Stratford, swirl mark removal Stratford ON, mobile paint correction Stratford, polish and compound Stratford
- **H1:** Paint Correction in Stratford, ON

## JSON-LD Schema
Paste into Wix → Page Settings → Advanced SEO → Custom Code (Head):

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Service",
  "name": "Paint Correction",
  "serviceType": "Automotive Paint Correction",
  "provider": {
    "@type": "LocalBusiness",
    "name": "Premier Detailing",
    "telephone": "+1-519-778-1310",
    "email": "premierdetail.stratford@gmail.com",
    "url": "https://premierdetailing.ca/paint-correction",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "77 Nile St",
      "addressLocality": "Stratford",
      "addressRegion": "ON",
      "postalCode": "N5A 4C6",
      "addressCountry": "CA"
    }
  },
  "areaServed": [
    {"@type": "City", "name": "Stratford, ON"},
    {"@type": "City", "name": "St. Marys, ON"},
    {"@type": "City", "name": "Mitchell, ON"},
    {"@type": "City", "name": "Tavistock, ON"},
    {"@type": "City", "name": "Listowel, ON"},
    {"@type": "City", "name": "New Hamburg, ON"},
    {"@type": "AdministrativeArea", "name": "Perth County, ON"}
  ]
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {"@type": "ListItem", "position": 1, "name": "Home", "item": "https://premierdetailing.ca/"},
    {"@type": "ListItem", "position": 2, "name": "Paint Correction", "item": "https://premierdetailing.ca/paint-correction"}
  ]
}
</script>

## Sections (in render order — stack order on mobile)

### Section 1 — Hero (DUPLICATE homepage Hero)
**Wix instruction:** Duplicate homepage Hero. Swap H1, subhead, and background image.

- **Background:** [IMG: close-up of vehicle paint mid-correction, machine polisher on dark paint with bright reflective gloss | alt: "Paint correction in Stratford Ontario" | filename: paint-correction-hero-bg.webp | aspect: 16:9]
- **H1:** Paint Correction in Stratford, ON
- **Subhead:** 1–3 step machine corrections that remove swirls, scratches, oxidation, and water spots — restoring depth and clarity before ceramic coating.
- **CTA Primary:** START YOUR QUOTE → `/contact`
- **CTA Secondary:** CALL NOW → `tel:+15197781310`

### Section 2 — Why Choose Us Split (DUPLICATE homepage Why Choose Us)
**Wix instruction:** Duplicate homepage Why Choose Us. Swap kicker, heading, body, photo, and CTA.

- **Kicker (gold):** WHY CHOOSE US
- **H2:** Paint Correction Done Right in Stratford
- **Body P1:** Paint correction is the difference between a car that looks clean and a car that looks new. We use dual-action machine polishers, microfiber and foam pads matched to your paint condition, and the right compound/polish combo to safely cut swirls, etching, and light scratches from clear coat.
- **Body P2:** Every correction is paired with a paint depth check and a fixed-step plan — 1-step enhancement, 2-step correction, or 3-step show-finish. We always tell you what's achievable before we start. Pair with [ceramic coating](/ceramic-coating) to lock in the finish for years.
- **CTA:** START YOUR QUOTE → `/contact`
- **Right-side photo:** [IMG: tech in branded shirt buffing a boat or dark vehicle, machine polisher in hand, glossy correction finish visible | alt: "Mobile paint correction service in Stratford ON" | filename: paint-correction-tech-buffing.webp | aspect: 4:5]

### Section 3 — 3-Steps Icon Grid (DUPLICATE homepage 3-Steps)
**Wix instruction:** Duplicate homepage 3-Steps. Keep gold accent on "3 EASY STEPS". Reword captions to paint correction process.

- **H2:** PAINT CORRECTION IN <span style="color:gold">3 EASY STEPS</span>
- **Card 1 icon:** phone-with-dollar
  - Caption: Book online or call. We confirm your appointment and quote your correction level upfront.
- **Card 2 icon:** vehicle-with-spray
  - Caption: Decon wash, clay bar, paint depth check, then machine correction at your home or workplace.
- **Card 3 icon:** ribbon-star
  - Caption: Final inspection under correction lights, walkthrough, and a finish that looks brand new.

### Section 4 — Reviews Block (DUPLICATE homepage Reviews)
**Wix instruction:** Duplicate homepage Reviews. Reuse same 3 testimonials.

- **H2:** Reviews
- **Subtitle:** What real Stratford customers who love what we do have to say
- **Card 1:** Kerry Melville  |  Stratford, ON  |  2025  |  5 stars
  - *Premier Detailing Stratford did an amazing job on my hardworking minivan. It looks fresh and clean again — like a whole new vehicle. Best part? I didn't even have to leave my house. The mobile service is super convenient, and the attention to detail really shows. Highly recommend! Thank you so much.*
- **Card 2:** Patrice Pletsch  |  Stratford, ON  |  2025  |  5 stars
  - *My car definitely needed Premier's help! The young men were up to the challenge. Friends and family were as thoroughly impressed with the end result as I was. Years of dirt and grandkids and dogs were removed. I will not hesitate to use or recommend Premier Detailing.*
- **Card 3:** Bruce Frazer  |  Stratford, ON  |  2023  |  5 stars
  - *On time, priced right, personable guys, fabulous job. Having them back for our other car.*

### Section 5 — Service Area Map Block (DUPLICATE homepage Map)
**Wix instruction:** Identical to homepage — no swaps.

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
- **CTA:** START YOUR QUOTE → `/contact`
- **Callout:** Travel is included within Stratford + 5 km. Outside that there's a travel fee based on round-trip distance. Anything past 30 km is case-by-case. Travel caps at 45 km. Start Your Quote to see if we can come to you.

### Section 6 — Bottom CTA Block (DUPLICATE homepage Bottom CTA)
**Wix instruction:** Duplicate homepage Bottom CTA. Headline swap to paint correction variant.

- **H2:** Book Your Paint Correction in Stratford, ON Today
- **Body:** Ready to bring back the depth and gloss of your paint? Whether it's a 1-step enhancement or a full multi-stage correction, we'll match the right approach to your paint and budget. Schedule your service today and let us handle the rest!
- **CTA Primary (filled black):** BOOK ONLINE NOW → `[SQUARE_BOOKING_URL]`
- **CTA Secondary (outlined):** CALL NOW → `tel:+15197781310`

### Section 7 — FAQ Accordion (DUPLICATE homepage FAQ)
**Wix instruction:** Duplicate homepage FAQ accordion. **Replace ALL homepage Q&As with these paint-correction-specific Q&As (per Q9 instruction).**

- **H2:** Paint Correction FAQ's
- **Accordion rows (gold chevron):**

  **Q: What Is Paint Correction?**
  A: Paint correction is the process of mechanically removing defects from your vehicle's clear coat — swirl marks, light scratches, water spots, oxidation, and holograms — using compounds, polishes, and machine polishers. The result is deeper, clearer, more reflective paint.

  **Q: What's The Difference Between 1-Step, 2-Step, And 3-Step Correction?**
  A: A 1-step enhancement removes light swirls and adds gloss in a single pass. A 2-step correction cuts deeper defects then refines the finish. A 3-step is a show-level correction for severely marked or dark paint. We'll measure your paint depth and recommend the right level.

  **Q: Will Paint Correction Remove Deep Scratches?**
  A: Scratches that haven't broken through the clear coat into the base color can usually be removed or significantly reduced. Anything you can catch a fingernail in is typically into the base coat and would need touch-up paint or a respray instead.

  **Q: How Long Does Paint Correction Take?**
  A: A 1-step enhancement is usually 4–6 hours. A 2-step is 6–10 hours. A 3-step show finish can run 1–2 full days. Vehicle size, paint hardness, and defect severity all factor in. We'll give you an honest time estimate with your quote.

  **Q: Should I Get Paint Correction Before Ceramic Coating?**
  A: Yes — always. Ceramic coating locks in whatever is underneath it. If you coat over swirls and scratches you're sealing them in for 2–5 years. Correction first, then [ceramic coating](/ceramic-coating) for long-term protection.

  **Q: Can You Do Paint Correction At My Home In Stratford?**
  A: Yes. We do mobile paint correction across Stratford and Perth County. We need a level, shaded spot (a garage or carport is ideal but not required) and access to power. We bring everything else.

  **Q: How Long Does Paint Correction Last?**
  A: The correction itself is permanent — those defects are physically gone. But new swirls can form from improper washing. Pair correction with ceramic coating and proper wash technique to keep the finish for years.

  **Q: Is Paint Correction Worth It On An Older Vehicle?**
  A: Often yes. Even on a 10+ year-old vehicle, correction can restore most of the original gloss and depth — frequently for a fraction of a paint job. We'll do an honest assessment before we quote.

## Internal Links to Place in Body Copy
- "ceramic coating" → `/ceramic-coating` (Why Choose Us body P2, FAQ "Should I Get Paint Correction Before Ceramic Coating")
- "car detailing" or "full auto detail" → `/auto-detailing` (Why Choose Us body P1 if pairing)
- "Start Your Quote" / "book online" → `/contact`
- "St. Marys" → `/mobile-detailing-st-marys` (Map block)
- "Mitchell" → `/mobile-detailing-mitchell` (Map block)
- "Tavistock" → `/mobile-detailing-tavistock` (Map block)
- "Listowel" → `/mobile-detailing-listowel` (Map block)
- "New Hamburg" → `/mobile-detailing-new-hamburg` (Map block)

## Image Manifest
| Filename | Description | Alt text | Aspect |
|---|---|---|---|
| paint-correction-hero-bg.webp | close-up of vehicle paint mid-correction, machine polisher reflective gloss | Paint correction in Stratford Ontario | 16:9 |
| paint-correction-tech-buffing.webp | technician buffing dark vehicle or boat with machine polisher | Mobile paint correction service in Stratford ON | 4:5 |

## Build Notes for Charlie
- FAQ block is fully replaced — do NOT carry homepage FAQs onto this page.
- Pull a "tech working" photo for the Why Choose Us right-side image. The homepage screenshot of you buffing the boat would work great here if it's in your Google Photos.
- Pricing not stated — if a tier table is needed for v2, flag it and we'll add a Pricing section archetype.
- Hero background should feel close-up + glossy + dark to differentiate from the homepage hero background while staying on-palette.
