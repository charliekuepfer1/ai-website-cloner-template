# About — Wix Build Spec
> Mirrors homepage design 1:1. Story-first page that builds trust before the conversion ask.

## Build Decisions Auto-Made
- **Internal links (Q2):** Auto Detailing + Contact (+ optional Reviews link in body).
- **About focus (Q7):** team-inclusive but Premier Detailing brand-first. Backstory beats: 4th season, mobile-first model, certified team, Stratford-rooted. Names (KB, Anita, Brayden) appear in a team callout — confirm spellings before publish.
- **3-Card Service Grid:** included per spec rule ("reuse on About as cross-link block").
- **No FAQ on About:** spec only requires FAQ on service pages and city pages. About uses Why Choose Us + Reviews for trust.

## SEO Metadata
- **URL slug:** `/about`
- **Title tag (≤60):** About Premier Detailing | Car Detailing in Stratford, ON
- **Meta description (140–160):** Meet Premier Detailing — Stratford's premium mobile detailing team, now in our 4th season serving Stratford, Perth County, and surrounding communities.
- **Primary keyword:** premier detailing Stratford
- **Secondary keywords:** about Premier Detailing, mobile detailer Stratford ON, Stratford car detailing team, Perth County detailer
- **H1:** About Premier Detailing in Stratford, ON

## JSON-LD Schema
Paste into Wix → Page Settings → Advanced SEO → Custom Code (Head):

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "AboutPage",
  "name": "About Premier Detailing",
  "url": "https://premierdetailing.ca/about",
  "mainEntity": {
    "@type": "LocalBusiness",
    "name": "Premier Detailing",
    "telephone": "+1-519-778-1310",
    "email": "premierdetail.stratford@gmail.com",
    "url": "https://premierdetailing.ca/",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "77 Nile St",
      "addressLocality": "Stratford",
      "addressRegion": "ON",
      "postalCode": "N5A 4C6",
      "addressCountry": "CA"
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
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {"@type": "ListItem", "position": 1, "name": "Home", "item": "https://premierdetailing.ca/"},
    {"@type": "ListItem", "position": 2, "name": "About", "item": "https://premierdetailing.ca/about"}
  ]
}
</script>

## Sections (in render order — stack order on mobile)

### Section 1 — Hero (DUPLICATE homepage Hero)
**Wix instruction:** Duplicate homepage Hero. Swap H1, subhead, background.

- **Background:** [IMG: dark glossy paint texture matching homepage hero | alt: "About Premier Detailing in Stratford Ontario" | filename: about-hero-bg.webp | aspect: 16:9]
- **H1:** About Premier Detailing
- **Subhead:** Stratford's premium mobile car detailing team — now in our 4th season serving Perth County drivers right at their doorstep.
- **CTA Primary:** START YOUR QUOTE → `/contact`
- **CTA Secondary:** CALL NOW → `tel:+15197781310`

### Section 2 — Why Choose Us Split — "Our Story" (DUPLICATE homepage Why Choose Us)
**Wix instruction:** Duplicate homepage Why Choose Us. Swap kicker, heading, body, photo.

- **Kicker (gold):** OUR STORY
- **H2:** Built For Stratford. Run From Stratford.
- **Body P1:** Premier Detailing started with a simple idea: most people don't have time to drop their car at a shop for half a day. So we built a mobile detailing business specifically for Stratford and Perth County drivers — we show up, we set up, we do the job right at your driveway, workplace, or wherever you park.
- **Body P2:** Now in our 4th season, we've grown from one truck and a passion for clean vehicles into a small certified team trusted by Stratford homeowners, businesses, dealerships, and show-vehicle owners. Every job is still done by someone who actually cares how the vehicle looks when we leave.
- **CTA:** START YOUR QUOTE → `/contact`
- **Right-side photo:** [IMG: team photo or hero photo of Charlie working on a vehicle — clean, in-action, Stratford setting | alt: "Premier Detailing team mobile detailing in Stratford ON" | filename: about-team-action.webp | aspect: 4:5]

### Section 3 — Why Choose Us Split — "Our Team" (DUPLICATE Why Choose Us, image-left variant)
**Wix instruction:** Duplicate Why Choose Us. If Wix supports a mirror variant, place photo on the LEFT this time for visual rhythm. Otherwise keep photo on right and continue.

- **Kicker (gold):** OUR TEAM
- **H2:** Real People, Real Results
- **Body P1:** Our team is certified, trained on professional-grade products, and obsessive about the details — wheel wells, door jambs, vent slats, the spots most detailers skip. We're locals. We live here. Many of our customers are neighbours and repeat clients.
- **Body P2:** Whether you're booking a full interior reset, a multi-stage paint correction, or a long-term ceramic coating, you're working with the same crew start to finish. No subcontracting, no surprises, no upsells you didn't ask for.
- **CTA:** START YOUR QUOTE → `/contact`
- **Right-side photo:** [IMG: team group photo OR action shot showing 2+ people working on a vehicle | alt: "Premier Detailing team members in Stratford Ontario" | filename: about-team-group.webp | aspect: 4:5]

### Section 4 — 3-Card Service Grid (DUPLICATE homepage Service Grid)
**Wix instruction:** Duplicate homepage 3-Card Service Grid. Identical to homepage version.

- **Card 1 — Auto Detailing:** photo + "Our car detailing service in Stratford, ON soothes all your interior & exterior needs." → `/auto-detailing`
- **Card 2 — Paint Correction:** photo + "1–3 step paint corrections, scratch removal. Upgrade your paint before coating." → `/paint-correction`
- **Card 3 — Ceramic Coating:** photo + "Long term protection, extreme gloss, hydrophobic properties, much easier maintenance." → `/ceramic-coating`

### Section 5 — Reviews Block (DUPLICATE homepage Reviews)
**Wix instruction:** Duplicate homepage Reviews. Same 3 testimonials.

- **H2:** Reviews
- **Subtitle:** What real Stratford customers who love what we do have to say
- 3 cards: Kerry Melville / Patrice Pletsch / Bruce Frazer (full text identical to homepage and auto-detailing.md)
- **Below the Reviews block, add a small text link:** "Read more [Premier Detailing reviews](/reviews) →"

### Section 6 — Service Area Map Block (DUPLICATE homepage Map)
**Wix instruction:** Identical to homepage.

- Same content as homepage Map block (Stratford map + locations list + travel callout + Start Your Quote CTA).

### Section 7 — Bottom CTA Block (DUPLICATE homepage Bottom CTA)
**Wix instruction:** Duplicate homepage Bottom CTA. No swap needed.

- **H2:** Book Your Mobile Car Detailing Near Me in Stratford, ON Today
- **Body:** Ready to book the easiest detail of your life? Whether you're looking for an entire reset or just regular maintenance, we have a service for you. Stop wasting your time looking for detailing — schedule your service today and let us handle the rest!
- **CTAs:** BOOK ONLINE NOW (→ Square) + CALL NOW (→ tel)

## Internal Links to Place in Body Copy
- "auto detailing" → `/auto-detailing` (Our Story body or service grid)
- "paint correction" → `/paint-correction` (Our Team body)
- "ceramic coating" → `/ceramic-coating` (Our Team body)
- "Start Your Quote" / "book online" → `/contact`
- "Premier Detailing reviews" → `/reviews` (under Reviews block)
- City links → in Map block

## Image Manifest
| Filename | Description | Alt text | Aspect |
|---|---|---|---|
| about-hero-bg.webp | dark glossy paint texture | About Premier Detailing in Stratford Ontario | 16:9 |
| about-team-action.webp | Charlie or team mid-detail on a vehicle in Stratford | Premier Detailing team mobile detailing in Stratford ON | 4:5 |
| about-team-group.webp | team group photo or 2+ people detailing | Premier Detailing team members in Stratford Ontario | 4:5 |

## Build Notes for Charlie
- **Team member names:** if you want KB, Anita, Brayden mentioned by name (and any others), drop a quick line per person and I'll work it into the Our Team body. Right now I've kept it brand-first.
- **Founding year:** "now in our 4th season" implies 2022 or 2023 start. If you want a specific year visible ("Founded 2022" / "Serving Stratford since 2023") confirm it and I'll add a small founded-year line to the Our Story body.
- **Certifications:** if you have specific cert badges (IDA, Gtechniq, IGL, etc.) we can add a small certifications strip below Our Team for trust signal. Flag and we'll add to v2.
- The "Our Team" section breaks the strict 1:1 mirror by adding a second Why Choose Us — only do this if comfortable. Otherwise, fold both paragraphs into one Why Choose Us section and delete this one.
