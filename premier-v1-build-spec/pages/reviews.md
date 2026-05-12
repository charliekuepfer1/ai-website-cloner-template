# Reviews — Wix Build Spec
> Mirrors homepage design 1:1. Trust page that mirrors the structure of Google Business Profile reviews.

## Build Decisions Auto-Made
- **Internal links (Q2):** Auto Detailing + Contact (every review card links a CTA back to /contact).
- **GBP structure mirror (Q5):** the page is scaffolded to match the look of a Google Business Profile reviews list — a top summary line ("X 5-star reviews on Google"), then a grid of testimonials, then a CTA to leave one. Charlie pastes additional reviews into the scaffold; **the live `share.google` URL was NOT fetched per hard rules**.
- **Review count placeholders:** `[GBP_REVIEW_COUNT]` and `[GBP_AVG_RATING]` are slots Charlie fills from his GBP dashboard.
- **City placement (Q13):** Scott Cherrey (Listowel) lives on `/mobile-detailing-listowel` — NOT here. He can still appear here too if Charlie wants the full reviews list; included below in the optional expansion slot.

## SEO Metadata
- **URL slug:** `/reviews`
- **Title tag (≤60):** Reviews | Premier Detailing in Stratford, ON
- **Meta description (140–160):** Read real Google reviews from Premier Detailing customers across Stratford and Perth County. Mobile car detailing rated 5 stars. Book online or call (519) 778-1310.
- **Primary keyword:** premier detailing reviews Stratford
- **Secondary keywords:** Premier Detailing Google reviews, car detailing reviews Stratford ON, mobile detailer reviews Perth County
- **H1:** Premier Detailing Reviews — Stratford, ON

## JSON-LD Schema
Paste into Wix → Page Settings → Advanced SEO → Custom Code (Head). **Update `reviewCount` and `ratingValue` to match Charlie's actual GBP numbers before publish.**

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "Premier Detailing",
  "url": "https://premierdetailing.ca/",
  "telephone": "+1-519-778-1310",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "77 Nile St",
    "addressLocality": "Stratford",
    "addressRegion": "ON",
    "postalCode": "N5A 4C6",
    "addressCountry": "CA"
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "[GBP_AVG_RATING]",
    "reviewCount": "[GBP_REVIEW_COUNT]",
    "bestRating": "5",
    "worstRating": "1"
  },
  "review": [
    {
      "@type": "Review",
      "author": {"@type": "Person", "name": "Kerry Melville"},
      "reviewRating": {"@type": "Rating", "ratingValue": "5", "bestRating": "5"},
      "datePublished": "2025-01-01",
      "reviewBody": "Premier Detailing Stratford did an amazing job on my hardworking minivan. It looks fresh and clean again — like a whole new vehicle. Best part? I didn't even have to leave my house. The mobile service is super convenient, and the attention to detail really shows. Highly recommend! Thank you so much."
    },
    {
      "@type": "Review",
      "author": {"@type": "Person", "name": "Patrice Pletsch"},
      "reviewRating": {"@type": "Rating", "ratingValue": "5", "bestRating": "5"},
      "datePublished": "2025-01-01",
      "reviewBody": "My car definitely needed Premier's help! The young men were up to the challenge. Friends and family were as thoroughly impressed with the end result as I was. Years of dirt and grandkids and dogs were removed. I will not hesitate to use or recommend Premier Detailing."
    },
    {
      "@type": "Review",
      "author": {"@type": "Person", "name": "Bruce Frazer"},
      "reviewRating": {"@type": "Rating", "ratingValue": "5", "bestRating": "5"},
      "datePublished": "2023-01-01",
      "reviewBody": "On time, priced right, personable guys, fabulous job. Having them back for our other car."
    },
    {
      "@type": "Review",
      "author": {"@type": "Person", "name": "Scott Cherrey"},
      "reviewRating": {"@type": "Rating", "ratingValue": "5", "bestRating": "5"},
      "datePublished": "2025-01-01",
      "reviewBody": "Hands down best cleaning job I've had done. Did amazing on my show truck and my old man's classic car, highly recommend these guys for any and all detail jobs."
    }
  ]
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {"@type": "ListItem", "position": 1, "name": "Home", "item": "https://premierdetailing.ca/"},
    {"@type": "ListItem", "position": 2, "name": "Reviews", "item": "https://premierdetailing.ca/reviews"}
  ]
}
</script>

## Sections (in render order — stack order on mobile)

### Section 1 — Hero (DUPLICATE homepage Hero)
**Wix instruction:** Duplicate homepage Hero. Swap H1, subhead, background.

- **Background:** [IMG: dark glossy paint texture matching homepage hero | alt: "Premier Detailing reviews in Stratford Ontario" | filename: reviews-hero-bg.webp | aspect: 16:9]
- **H1:** Premier Detailing Reviews
- **Subhead:** What real customers across Stratford and Perth County say after we've left their driveway. Every review below is from our verified Google Business Profile.
- **CTA Primary:** START YOUR QUOTE → `/contact`
- **CTA Secondary:** CALL NOW → `tel:+15197781310`

### Section 2 — Review Summary Strip (custom — uses homepage Why Choose Us as container)
**Wix instruction:** Reuse the Why Choose Us section as a centered single-column strip. No image. Centered text.

- **Kicker (gold):** RATED ON GOOGLE
- **H2:** [GBP_AVG_RATING] / 5  ·  [GBP_REVIEW_COUNT] verified reviews
- **Body:** Premier Detailing has earned a top rating from drivers across Stratford, St. Marys, Mitchell, Tavistock, Listowel, New Hamburg, and the wider Perth County area. Every review below is pulled from our Google Business Profile.
- **CTA (gold pill):** WRITE A REVIEW ON GOOGLE → `[GBP_REVIEW_LINK]`

### Section 3 — Reviews Grid (DUPLICATE homepage Reviews — extended)
**Wix instruction:** Duplicate the homepage Reviews block. Instead of 3 cards, build a 3-column responsive grid that holds 9 cards (3 rows). On mobile, stacks to 1 column.

**Card format — match homepage exactly:**
- Top: Name (white serif)
- Sub: City, ON  |  Year  (gold meta line)
- 5-star row in gold
- Italic body text

**Cards:**

1. **Kerry Melville** — Stratford, ON  |  2025  |  ★★★★★
   *Premier Detailing Stratford did an amazing job on my hardworking minivan. It looks fresh and clean again — like a whole new vehicle. Best part? I didn't even have to leave my house. The mobile service is super convenient, and the attention to detail really shows. Highly recommend! Thank you so much.*

2. **Patrice Pletsch** — Stratford, ON  |  2025  |  ★★★★★
   *My car definitely needed Premier's help! The young men were up to the challenge. Friends and family were as thoroughly impressed with the end result as I was. Years of dirt and grandkids and dogs were removed. I will not hesitate to use or recommend Premier Detailing.*

3. **Bruce Frazer** — Stratford, ON  |  2023  |  ★★★★★
   *On time, priced right, personable guys, fabulous job. Having them back for our other car.*

4. **Scott Cherrey** — Listowel, ON  |  2025  |  ★★★★★
   *Hands down best cleaning job I've had done. Did amazing on my show truck and my old man's classic car, highly recommend these guys for any and all detail jobs.*

5–9. **[REVIEW SLOT — paste from Google Business Profile]**
   - Name:
   - City, ON  |  Year:
   - Stars:
   - Body:
   *(Repeat for slots 5, 6, 7, 8, 9. Charlie copies 5 additional reviews from his GBP dashboard. If he has fewer than 9 total, delete the empty slots — never publish empty cards.)*

### Section 4 — Service Area Map Block (DUPLICATE homepage Map)
**Wix instruction:** Identical to homepage.

- Stratford map + city list + travel callout + Start Your Quote CTA (same as homepage)

### Section 5 — Bottom CTA Block (DUPLICATE homepage Bottom CTA)
**Wix instruction:** Duplicate homepage Bottom CTA.

- **H2:** Book Your Mobile Car Detailing Near Me in Stratford, ON Today
- **Body:** Join hundreds of happy Stratford and Perth County drivers. Stop wasting your time looking for detailing — schedule your service today and let us handle the rest!
- **CTAs:** BOOK ONLINE NOW (→ Square) + CALL NOW (→ tel)

## Internal Links to Place in Body Copy
- "auto detailing" or "mobile car detailing" → `/auto-detailing`
- "Start Your Quote" / "book online" → `/contact`
- Implicit city links in any review meta where it makes sense (Listowel review → could anchor "Listowel, ON" → `/mobile-detailing-listowel`)

## Image Manifest
| Filename | Description | Alt text | Aspect |
|---|---|---|---|
| reviews-hero-bg.webp | dark glossy paint texture | Premier Detailing reviews in Stratford Ontario | 16:9 |

## Build Notes for Charlie
- **GBP placeholders to fill:**
  - `[GBP_AVG_RATING]` → e.g., "4.9" or "5.0" — read from your GBP dashboard.
  - `[GBP_REVIEW_COUNT]` → e.g., "52" — read from your GBP dashboard.
  - `[GBP_REVIEW_LINK]` → the direct "leave a review" URL for your GBP listing. From your GBP dashboard, click "Get more reviews" → copy the short review link.
- **Pull 5 more reviews** from your GBP into slots 5–9. Tag each with origin city if known. Any review from St. Marys / Mitchell / Tavistock / New Hamburg → forward to me so I can also drop it onto that city's page.
- **I did NOT fetch the `share.google` URL you sent.** Hard rule per spec — no live URL crawling. Schema is structured to mirror GBP review schema 1:1, so when Google crawls it correctly the rich-results stars can appear in search.
- **Schema review count must match published cards.** If you only paste 4 reviews total (the 4 listed above), update the schema `reviewCount` to a realistic GBP number (not 4) — Google compares `aggregateRating.reviewCount` to GBP and flags inconsistency.
