# Auto Detailing — Wix Build Spec
> Mirrors homepage design 1:1. Duplicate referenced homepage sections in Wix and paste the content below. Charlie pulls real photos from Google Photos for every `[IMG]` slot.

## Build Decisions Auto-Made
- **Primary keyword override (Q1):** "car detailing in Stratford ON" applied per Charlie's confirmation. All H1/title strings finish with `Stratford, ON`.
- **Internal link defaults (Q2):** every page links to Auto Detailing + Contact at minimum. This page links out to Paint Correction + Ceramic Coating + Contact.
- **BOOK ONLINE destination (Q4):** external Square booking flow. Use placeholder `[SQUARE_BOOKING_URL]` — Charlie pastes the actual Square URL once at sitewide level (Wix global button setting).
- **FAQ duplication (Q9):** homepage FAQ block duplicated onto this page verbatim (Charlie confirmed). SEO-optimized answer copy drafted below where homepage answer text not visible in screenshots.
- **Extra keywords (Q8):** "Perth County car detailing", "mobile detailer near me", "interior detailing Stratford", "exterior detailing Stratford", "car wash Stratford" woven into body copy.

## SEO Metadata
- **URL slug:** `/auto-detailing`
- **Title tag (≤60):** Mobile Car Detailing in Stratford, ON | Premier Detailing
- **Meta description (140–160):** Premium mobile car detailing in Stratford, ON. Full interior + exterior service brought to your home or workplace. Book online or call (519) 778-1310.
- **Primary keyword:** car detailing in Stratford ON
- **Secondary keywords:** mobile auto detailing Stratford, car detailing Perth County, interior detailing Stratford ON, exterior detailing Stratford ON, mobile detailer near me Stratford, car wash Stratford ON
- **H1:** Mobile Car Detailing in Stratford, ON

## JSON-LD Schema
Paste into Wix → Page Settings → Advanced SEO → Custom Code (Head):

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Service",
  "name": "Mobile Car Detailing",
  "serviceType": "Mobile Auto Detailing",
  "provider": {
    "@type": "LocalBusiness",
    "name": "Premier Detailing",
    "telephone": "+1-519-778-1310",
    "email": "premierdetail.stratford@gmail.com",
    "url": "https://premierdetailing.ca/auto-detailing",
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
  ],
  "offers": {
    "@type": "Offer",
    "availability": "https://schema.org/InStock",
    "url": "https://premierdetailing.ca/contact"
  }
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {"@type": "ListItem", "position": 1, "name": "Home", "item": "https://premierdetailing.ca/"},
    {"@type": "ListItem", "position": 2, "name": "Auto Detailing", "item": "https://premierdetailing.ca/auto-detailing"}
  ]
}
</script>

## Sections (in render order — stack order on mobile)

### Section 1 — Hero (DUPLICATE homepage Hero)
**Wix instruction:** Duplicate homepage Hero section. Swap H1 and subhead only.

- **Background:** [IMG: dark glossy paint surface, abstract reflective texture matching homepage hero | alt: "Mobile car detailing in Stratford Ontario" | filename: auto-detailing-hero-bg.webp | aspect: 16:9]
- **H1:** Mobile Car Detailing in Stratford, ON
- **Subhead:** Full interior and exterior detailing brought to your driveway, workplace, or anywhere across Perth County. Premium care — no shop drop-off, no wasted half-day.
- **CTA Primary:** START YOUR QUOTE → `/contact`
- **CTA Secondary:** CALL NOW → `tel:+15197781310`

### Section 2 — Why Choose Us Split (DUPLICATE homepage Why Choose Us)
**Wix instruction:** Duplicate homepage Why Choose Us split. Swap kicker, heading, body, CTA, and photo.

- **Kicker (gold):** WHY CHOOSE US
- **H2:** Stratford's Trusted Mobile Car Detailers
- **Body P1:** We bring professional car detailing to your driveway in Stratford and across Perth County. Interior shampoo, exterior wash, clay bar, sealant, wheels, glass, trim — done on-site by a certified team. No shop drop-off. No rental car. No half-day burned.
- **Body P2:** Fixed pricing upfront. No surprises on-site unless the condition is worse than expected — and we'll always tell you before we start. Now in our 4th season serving Stratford, St. Marys, Mitchell, Tavistock, Listowel, New Hamburg and the surrounding Perth County area.
- **CTA:** START YOUR QUOTE → `/contact`
- **Right-side photo:** [IMG: clean white SUV exterior shot showing reflective paint and detailed wheels, on a residential driveway | alt: "Mobile car detailing service in Stratford ON driveway" | filename: auto-detailing-suv-driveway.webp | aspect: 4:5]

### Section 3 — 3-Steps Icon Grid (DUPLICATE homepage 3-Steps)
**Wix instruction:** Duplicate homepage 3-Steps section. Keep gold accent on "3 EASY STEPS". Reword each card caption to auto detailing.

- **H2:** SIMPLE MOBILE CAR DETAILING IN <span style="color:gold">3 EASY STEPS</span>
- **Card 1 icon:** phone-with-dollar (homepage icon — keep)
  - Caption: Book online or call. We confirm your appointment and lock in a fixed quote.
- **Card 2 icon:** vehicle-with-spray (homepage icon — keep)
  - Caption: We arrive on-site with pro equipment and detail your interior and exterior at your location.
- **Card 3 icon:** ribbon-star (homepage icon — keep)
  - Caption: Final walkthrough, payment, and a vehicle that looks like new.

### Section 4 — Reviews Block (DUPLICATE homepage Reviews)
**Wix instruction:** Duplicate homepage Reviews section. Reuse the same 3 testimonials Charlie already pulled from Google.

- **H2:** Reviews
- **Subtitle:** What real Stratford customers who love what we do have to say
- **Card 1:**
  - Name: Kerry Melville
  - Meta: Stratford, ON  |  2025
  - Stars: 5
  - Body (italic): *Premier Detailing Stratford did an amazing job on my hardworking minivan. It looks fresh and clean again — like a whole new vehicle. Best part? I didn't even have to leave my house. The mobile service is super convenient, and the attention to detail really shows. Highly recommend! Thank you so much.*
- **Card 2:**
  - Name: Patrice Pletsch
  - Meta: Stratford, ON  |  2025
  - Stars: 5
  - Body: *My car definitely needed Premier's help! The young men were up to the challenge. Friends and family were as thoroughly impressed with the end result as I was. Years of dirt and grandkids and dogs were removed. I will not hesitate to use or recommend Premier Detailing.*
- **Card 3:**
  - Name: Bruce Frazer
  - Meta: Stratford, ON  |  2023
  - Stars: 5
  - Body: *On time, priced right, personable guys, fabulous job. Having them back for our other car.*

### Section 5 — Service Area Map Block (DUPLICATE homepage Map)
**Wix instruction:** Duplicate homepage Service Area Map block exactly. No changes — identical to homepage.

- **H2 (above block):** Serving Stratford, ON & surrounding communities
- **Left:** Embedded Google Map of Stratford (homepage embed — keep)
- **Right list ("Locations include:"):**
  - [Stratford, ON](/) 
  - [St. Marys, ON](/mobile-detailing-st-marys)
  - [Mitchell, ON](/mobile-detailing-mitchell)
  - [Tavistock, ON](/mobile-detailing-tavistock)
  - [Listowel, ON](/mobile-detailing-listowel)
  - [New Hamburg, ON](/mobile-detailing-new-hamburg)
  - + more
- **CTA (gold pill):** START YOUR QUOTE → `/contact`
- **Callout (gold-bordered):** Travel is included within Stratford + 5 km. Outside that there's a travel fee based on round-trip distance. Anything past 30 km is case-by-case. Travel caps at 45 km. Start Your Quote to see if we can come to you.

### Section 6 — Bottom CTA Block (DUPLICATE homepage Bottom CTA)
**Wix instruction:** Duplicate homepage Bottom CTA (gold band). No swaps needed — Stratford headline matches.

- **Background:** Gold band (`#D4AF37`)
- **H2:** Book Your Mobile Car Detailing Near Me in Stratford, ON Today
- **Body:** Ready to book the easiest detail of your life? Whether you're looking for an entire reset or just regular maintenance, we have a service for you. Stop wasting your time looking for detailing — schedule your service today and let us handle the rest!
- **CTA Primary (filled black):** BOOK ONLINE NOW → `[SQUARE_BOOKING_URL]`
- **CTA Secondary (outlined):** CALL NOW → `tel:+15197781310`

### Section 7 — FAQ Accordion (DUPLICATE homepage FAQ)
**Wix instruction:** Duplicate homepage FAQ accordion. Heading swap only. Q&A list mirrors homepage exactly.

- **H2:** Auto Detailing FAQ's
- **Accordion rows (gold chevron):**

  **Q: What Is Mobile Auto Detailing?**
  A: Mobile auto detailing is a full interior and exterior car detail done at your home, workplace, or wherever you park — no shop drop-off required. Premier Detailing brings water, power, and pro-grade equipment to you anywhere in Stratford and Perth County.

  **Q: Can You Come To Any Stratford Business Or Home?**
  A: Yes. We service residential driveways, workplaces, parking lots, and dealerships across Stratford, St. Marys, Mitchell, Tavistock, Listowel, New Hamburg and surrounding Perth County communities. As long as we can park safely beside the vehicle, we can detail it on-site.

  **Q: How Long Does It Take?**
  A: A standard interior + exterior detail runs 2–4 hours depending on vehicle size and condition. Paint correction and ceramic coating add additional time. We'll give you an honest time estimate with your quote.

  **Q: How Often Should You Get A Full Detail?**
  A: Most Stratford drivers benefit from a full detail every 4–6 months — twice a year minimum. Ontario salt, slush, UV, and road grime do real damage. Our maintenance plans keep your vehicle looking new year-round.

  **Q: Do You Need Anything From Me?**
  A: Just a parking spot beside the vehicle and access to the keys. We bring our own water, power, products, and equipment. If outdoor access to a hose or outlet is available we'll happily use it, but it's never required.

  **Q: What Forms Of Payment Do You Take?**
  A: Cash, e-transfer, credit, and debit. Payment is collected on completion after your walkthrough.

  **Q: Do I Need to be Present While My Car is Detailed?**
  A: No. Many of our Stratford clients leave the keys with us and head into work or run errands. We text you when we arrive, when we're done, and walk you through the finished vehicle on pickup.

  **Q: Is Car Detailing Worth It?**
  A: For most vehicles, yes — regular detailing protects resale value, extends paint life, removes contaminants that cause long-term damage, and makes daily driving more enjoyable. For show vehicles or leased vehicles approaching turn-in, it's essentially mandatory.

## Internal Links to Place in Body Copy
- "paint correction" → `/paint-correction` (place in Why Choose Us body P1 or FAQ "Is Car Detailing Worth It")
- "ceramic coating" → `/ceramic-coating` (place in Why Choose Us body P1 or FAQ "Is Car Detailing Worth It")
- "book online" or "Start Your Quote" → `/contact`
- "St. Marys" → `/mobile-detailing-st-marys` (in Map block list)
- "Mitchell" → `/mobile-detailing-mitchell` (in Map block list)
- "Tavistock" → `/mobile-detailing-tavistock` (in Map block list)
- "Listowel" → `/mobile-detailing-listowel` (in Map block list)
- "New Hamburg" → `/mobile-detailing-new-hamburg` (in Map block list)

## Image Manifest (full list for Charlie's photo-pull pass)
| Filename | Description | Alt text | Aspect |
|---|---|---|---|
| auto-detailing-hero-bg.webp | dark glossy paint surface, abstract reflective texture | Mobile car detailing in Stratford Ontario | 16:9 |
| auto-detailing-suv-driveway.webp | clean white SUV exterior, residential driveway, detailed wheels | Mobile car detailing service in Stratford ON driveway | 4:5 |

## Build Notes for Charlie
- This page is the **#1 traffic-intent page**. Build first.
- All section archetypes are duplicates of homepage — no new design.
- Use the same homepage 3 testimonials in the Reviews block.
- Map block and Bottom CTA are identical to homepage; just paste.
- FAQ heading changes from "FAQ's" to "Auto Detailing FAQ's"; questions match homepage.
- `[SQUARE_BOOKING_URL]` — paste your Square booking link at the Wix global button setting so every BOOK ONLINE NOW button picks it up sitewide.
- Pricing not invented anywhere on this page. If you want a pricing tier visible, flag and we'll add a Pricing section in v2.
