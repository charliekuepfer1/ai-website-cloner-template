# Ceramic Coating — Wix Build Spec
> Mirrors homepage design 1:1. Duplicate referenced homepage sections in Wix and paste the content below.

## Build Decisions Auto-Made
- **Internal links (Q2):** Paint Correction + Auto Detailing + Contact (ceramic coating funnels naturally from these).
- **Service-specific FAQ (Q9 / Q10):** unique FAQ drafted below — homepage FAQs replaced per Charlie's instruction.
- **BOOK ONLINE destination (Q4):** Square external booking, sitewide button.
- **Pricing:** not invented.

## SEO Metadata
- **URL slug:** `/ceramic-coating`
- **Title tag (≤60):** Ceramic Coating in Stratford, ON | Premier Detailing
- **Meta description (140–160):** Professional ceramic coating in Stratford, ON. Long-term gloss, hydrophobic protection, easier maintenance. Book online or call (519) 778-1310.
- **Primary keyword:** ceramic coating Stratford ON
- **Secondary keywords:** ceramic coating Perth County, mobile ceramic coating Stratford, paint protection Stratford ON, hydrophobic coating Stratford, glass ceramic sealant Stratford
- **H1:** Ceramic Coating in Stratford, ON

## JSON-LD Schema
Paste into Wix → Page Settings → Advanced SEO → Custom Code (Head):

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Service",
  "name": "Ceramic Coating",
  "serviceType": "Automotive Ceramic Coating",
  "provider": {
    "@type": "LocalBusiness",
    "name": "Premier Detailing",
    "telephone": "+1-519-778-1310",
    "email": "premierdetail.stratford@gmail.com",
    "url": "https://premierdetailing.ca/ceramic-coating",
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
    {"@type": "ListItem", "position": 2, "name": "Ceramic Coating", "item": "https://premierdetailing.ca/ceramic-coating"}
  ]
}
</script>

## Sections (in render order — stack order on mobile)

### Section 1 — Hero (DUPLICATE homepage Hero)
**Wix instruction:** Duplicate homepage Hero. Swap H1, subhead, and background.

- **Background:** [IMG: ultra-glossy black vehicle paint with water beading hydrophobic effect | alt: "Ceramic coating in Stratford Ontario" | filename: ceramic-coating-hero-bg.webp | aspect: 16:9]
- **H1:** Ceramic Coating in Stratford, ON
- **Subhead:** Long-term gloss, hydrophobic protection, and easier maintenance — professional ceramic coatings applied at your driveway anywhere in Perth County.
- **CTA Primary:** START YOUR QUOTE → `/contact`
- **CTA Secondary:** CALL NOW → `tel:+15197781310`

### Section 2 — Why Choose Us Split (DUPLICATE homepage Why Choose Us)
**Wix instruction:** Duplicate homepage Why Choose Us. Swap kicker, heading, body, photo, CTA.

- **Kicker (gold):** WHY CHOOSE US
- **H2:** Stratford Ceramic Coatings That Actually Last
- **Body P1:** Ceramic coating bonds to your clear coat to create a hydrophobic, UV-stable, chemical-resistant layer that lasts years — not weeks like wax. The result is deeper gloss, easier washing, and real protection against Ontario salt, road grime, bird droppings, and sun fade.
- **Body P2:** Every coating job starts with a full decon wash and, where needed, [paint correction](/paint-correction) — because whatever's under the coating gets locked in. We apply pro-grade coatings on-site in Stratford and across Perth County, with clear cure-time guidance you can actually follow.
- **CTA:** START YOUR QUOTE → `/contact`
- **Right-side photo:** [IMG: dark vehicle with extreme reflective gloss after ceramic coating application, in a garage or driveway | alt: "Ceramic coating service in Stratford ON" | filename: ceramic-coating-glossy-vehicle.webp | aspect: 4:5]

### Section 3 — 3-Steps Icon Grid (DUPLICATE homepage 3-Steps)
**Wix instruction:** Duplicate homepage 3-Steps. Reword captions to ceramic coating process.

- **H2:** CERAMIC COATING IN <span style="color:gold">3 EASY STEPS</span>
- **Card 1 icon:** phone-with-dollar
  - Caption: Book online or call. We confirm package, vehicle, and prep level upfront.
- **Card 2 icon:** vehicle-with-spray
  - Caption: Full decon wash, clay bar, panel wipe, optional paint correction — then coating applied panel by panel.
- **Card 3 icon:** ribbon-star
  - Caption: Cure-time walkthrough, aftercare instructions, and a finish protected for years.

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
- **CTA:** START YOUR QUOTE → `/contact`
- **Callout:** Travel is included within Stratford + 5 km. Outside that there's a travel fee based on round-trip distance. Anything past 30 km is case-by-case. Travel caps at 45 km. Start Your Quote to see if we can come to you.

### Section 6 — Bottom CTA Block (DUPLICATE homepage Bottom CTA)
**Wix instruction:** Duplicate homepage Bottom CTA. Headline swap.

- **H2:** Book Your Ceramic Coating in Stratford, ON Today
- **Body:** Ready to lock in gloss and protection for years? Whether you want paint, wheels, glass, or interior coatings, we'll spec the right package for your vehicle and budget. Schedule your service today and let us handle the rest!
- **CTA Primary (filled black):** BOOK ONLINE NOW → `[SQUARE_BOOKING_URL]`
- **CTA Secondary (outlined):** CALL NOW → `tel:+15197781310`

### Section 7 — FAQ Accordion (DUPLICATE homepage FAQ)
**Wix instruction:** Duplicate homepage FAQ. **Replace ALL homepage Q&As with these ceramic-coating-specific Q&As (per Q9 instruction).**

- **H2:** Ceramic Coating FAQ's
- **Accordion rows (gold chevron):**

  **Q: What Is Ceramic Coating?**
  A: Ceramic coating is a liquid polymer that chemically bonds to your clear coat. Once cured it creates a hard, hydrophobic, UV-stable layer that protects against contaminants, makes the vehicle far easier to wash, and adds noticeable gloss.

  **Q: How Long Does Ceramic Coating Last?**
  A: Quality professional coatings last 2–5+ years depending on the product, prep, and aftercare. We'll match the coating tier to how long you plan to keep the vehicle and what kind of driving you do.

  **Q: Is Ceramic Coating Better Than Wax Or Sealant?**
  A: Yes. Wax lasts weeks, sealants last months, ceramic coatings last years. Ceramic also offers higher chemical and UV resistance and far better hydrophobic behaviour — water sheets and beads off instead of sitting on the panel.

  **Q: Do I Need Paint Correction Before Ceramic Coating?**
  A: Usually yes. Whatever's under the coating gets locked in for years. If your paint has swirls or scratches, we recommend pairing the coating with [paint correction](/paint-correction) so you're sealing in a finish you're happy with.

  **Q: Can You Coat Wheels, Glass, And Interior Too?**
  A: Yes. We offer dedicated wheel coatings, glass ceramic sealants for hydrophobic windshields, and interior ceramic coatings for leather, fabric, and trim. Ask about a full-vehicle package.

  **Q: Can Ceramic Coating Be Done At My Home In Stratford?**
  A: Yes. We do mobile ceramic coatings at your driveway, garage, or workplace across Stratford and Perth County. A covered, dust-free environment helps the coating cure best — a garage is ideal, but not required.

  **Q: How Soon Can I Drive The Car After Coating?**
  A: Typically within a few hours, but full cure can take 24–48 hours. We give you a clear aftercare sheet — no washes, no rain exposure if avoidable, and no parking under trees for the first 1–2 days.

  **Q: How Should I Wash A Ceramic Coated Vehicle?**
  A: Two-bucket method with a pH-neutral car shampoo, microfiber wash mitt, and microfiber drying towel. Avoid touchless car washes with harsh chemicals and never use brush-style automatic washes. Maintain it well and the coating lasts longer.

## Internal Links to Place in Body Copy
- "paint correction" → `/paint-correction` (Why Choose Us body P2, FAQ "Do I Need Paint Correction Before Ceramic Coating")
- "full detail" or "auto detailing" → `/auto-detailing` (Why Choose Us or FAQ)
- "Start Your Quote" / "book online" → `/contact`
- "St. Marys" → `/mobile-detailing-st-marys`
- "Mitchell" → `/mobile-detailing-mitchell`
- "Tavistock" → `/mobile-detailing-tavistock`
- "Listowel" → `/mobile-detailing-listowel`
- "New Hamburg" → `/mobile-detailing-new-hamburg`

## Image Manifest
| Filename | Description | Alt text | Aspect |
|---|---|---|---|
| ceramic-coating-hero-bg.webp | ultra-glossy black vehicle paint with water beading | Ceramic coating in Stratford Ontario | 16:9 |
| ceramic-coating-glossy-vehicle.webp | dark vehicle with extreme reflective gloss after ceramic coating | Ceramic coating service in Stratford ON | 4:5 |

## Build Notes for Charlie
- The homepage Ceramic Coating card photo (dark vehicle, glossy, garage setting) is a perfect candidate for the Why Choose Us right-side photo here.
- If you offer specific coating brands/tiers (Gtechniq, Cquartz, IGL, etc.) let me know for v2 — we can add a tier table.
- FAQ fully replaces homepage FAQ — do not carry homepage Q&As here.
