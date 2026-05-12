# Gallery — Wix Build Spec
> Mirrors homepage design 1:1. Visual proof page — every image earns its alt text.

## Build Decisions Auto-Made
- **Internal links (Q2):** Auto Detailing + Paint Correction + Ceramic Coating + Contact (gallery is bottom-funnel — every category should bounce to its service page).
- **Layout (Q6):** **categorized grid** — three sections (Auto Detailing / Paint Correction / Ceramic Coating), 6 image slots each = 18 total. Categorized beats chronological for SEO (alt text and headings cluster around each service keyword) and for UX (visitors filter by what they're shopping for).
- **No FAQ on Gallery.**

## SEO Metadata
- **URL slug:** `/gallery`
- **Title tag (≤60):** Car Detailing Gallery | Premier Detailing Stratford, ON
- **Meta description (140–160):** Before-and-after photos of mobile car detailing, paint correction, and ceramic coating in Stratford and Perth County. Book online or call (519) 778-1310.
- **Primary keyword:** car detailing gallery Stratford
- **Secondary keywords:** car detailing before after Stratford ON, paint correction gallery Stratford, ceramic coating photos Stratford, mobile detailer gallery Perth County
- **H1:** Car Detailing Gallery — Stratford, ON

## JSON-LD Schema
Paste into Wix → Page Settings → Advanced SEO → Custom Code (Head):

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "ImageGallery",
  "name": "Premier Detailing — Car Detailing Gallery",
  "url": "https://premierdetailing.ca/gallery",
  "description": "Before-and-after photos of mobile car detailing, paint correction, and ceramic coating in Stratford and Perth County.",
  "author": {
    "@type": "LocalBusiness",
    "name": "Premier Detailing",
    "telephone": "+1-519-778-1310",
    "url": "https://premierdetailing.ca/"
  }
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {"@type": "ListItem", "position": 1, "name": "Home", "item": "https://premierdetailing.ca/"},
    {"@type": "ListItem", "position": 2, "name": "Gallery", "item": "https://premierdetailing.ca/gallery"}
  ]
}
</script>

## Sections (in render order — stack order on mobile)

### Section 1 — Hero (DUPLICATE homepage Hero)
**Wix instruction:** Duplicate homepage Hero. Swap H1, subhead, background.

- **Background:** [IMG: dark glossy paint texture matching homepage hero | alt: "Car detailing gallery in Stratford Ontario" | filename: gallery-hero-bg.webp | aspect: 16:9]
- **H1:** Car Detailing Gallery
- **Subhead:** Real vehicles from Stratford and Perth County — detailing, paint correction, and ceramic coating jobs done on-site at our customers' driveways.
- **CTA Primary:** START YOUR QUOTE → `/contact`
- **CTA Secondary:** CALL NOW → `tel:+15197781310`

### Section 2 — Category 1: Auto Detailing Gallery
**Wix instruction:** Build a 3-column responsive image grid (2 rows of 3 = 6 images). Square 1:1 thumbnails. Click → lightbox enlarges. On mobile, 1 column stack.

- **H2:** Mobile Car Detailing — Stratford, ON
- **Intro line:** Full interior + exterior details done at our customers' homes and workplaces across Stratford and Perth County. [See Auto Detailing service →](/auto-detailing)

- **Image grid (6 slots):**
  | Filename | Description | Alt text |
  |---|---|---|
  | gallery-auto-1.webp | interior detail — clean dashboard and console after shampoo | Mobile interior car detailing in Stratford ON — dashboard after |
  | gallery-auto-2.webp | exterior wash — clean dark sedan with reflective paint | Mobile exterior car detailing Stratford ON — sedan after |
  | gallery-auto-3.webp | wheels detailed — close-up of polished alloys | Wheel detailing in Stratford ON close-up |
  | gallery-auto-4.webp | minivan interior after detail (Patrice Pletsch–type job) | Minivan interior detailing in Stratford ON |
  | gallery-auto-5.webp | engine bay detail — clean dressed engine | Engine bay detailing in Stratford ON |
  | gallery-auto-6.webp | full vehicle exterior — pickup truck post-detail | Mobile pickup truck detailing in Stratford ON |

### Section 3 — Category 2: Paint Correction Gallery
**Wix instruction:** Duplicate Section 2 grid. Same layout.

- **H2:** Paint Correction — Stratford, ON
- **Intro line:** Swirls, scratches, oxidation, and water spots removed by 1–3 step machine correction. [See Paint Correction service →](/paint-correction)

- **Image grid (6 slots):**
  | Filename | Description | Alt text |
  |---|---|---|
  | gallery-pc-1.webp | before/after split on dark paint — swirl marks removed | Paint correction before after in Stratford ON — swirl removal |
  | gallery-pc-2.webp | machine polisher in action on dark paint | Machine paint correction in Stratford ON |
  | gallery-pc-3.webp | close-up of corrected paint with sharp reflection | Paint correction gloss in Stratford ON close-up |
  | gallery-pc-4.webp | scratch removal before/after panel | Scratch removal Stratford ON before and after |
  | gallery-pc-5.webp | classic car / show truck paint correction (Scott Cherrey–style job) | Show truck paint correction in Perth County |
  | gallery-pc-6.webp | boat paint correction (homepage Paint Correction card photo–style) | Boat paint correction in Stratford Ontario |

### Section 4 — Category 3: Ceramic Coating Gallery
**Wix instruction:** Duplicate Section 2 grid.

- **H2:** Ceramic Coating — Stratford, ON
- **Intro line:** Hydrophobic, high-gloss ceramic coatings applied at home or in the garage across Perth County. [See Ceramic Coating service →](/ceramic-coating)

- **Image grid (6 slots):**
  | Filename | Description | Alt text |
  |---|---|---|
  | gallery-cc-1.webp | water beading on freshly coated black paint | Ceramic coating water beading in Stratford ON |
  | gallery-cc-2.webp | coating application — gloved hand wiping coating with microfiber | Ceramic coating application in Stratford ON |
  | gallery-cc-3.webp | dark vehicle with extreme reflective gloss post-coating | Ceramic coating gloss in Stratford ON |
  | gallery-cc-4.webp | wheel ceramic coating — close-up of coated wheel | Wheel ceramic coating in Stratford ON |
  | gallery-cc-5.webp | full-vehicle coated sedan in garage setting | Full vehicle ceramic coating in Perth County |
  | gallery-cc-6.webp | glass ceramic sealant — hydrophobic windshield beading | Glass ceramic sealant in Stratford ON windshield |

### Section 5 — Service Area Map Block (DUPLICATE homepage Map)
**Wix instruction:** Identical to homepage.

- Stratford map + city list + travel callout + Start Your Quote CTA.

### Section 6 — Bottom CTA Block (DUPLICATE homepage Bottom CTA)
**Wix instruction:** Duplicate homepage Bottom CTA.

- **H2:** Book Your Mobile Car Detailing Near Me in Stratford, ON Today
- **Body:** Want results like these on your vehicle? Schedule your service today and let us handle the rest!
- **CTAs:** BOOK ONLINE NOW (→ Square) + CALL NOW (→ tel)

## Internal Links to Place in Body Copy
- "Auto Detailing service" → `/auto-detailing` (Section 2 intro)
- "Paint Correction service" → `/paint-correction` (Section 3 intro)
- "Ceramic Coating service" → `/ceramic-coating` (Section 4 intro)
- "Start Your Quote" / "book online" → `/contact`
- City links → in Map block

## Image Manifest
| Filename | Description | Alt text | Aspect |
|---|---|---|---|
| gallery-hero-bg.webp | dark glossy paint texture | Car detailing gallery in Stratford Ontario | 16:9 |
| gallery-auto-1.webp | interior detail — clean dashboard and console | Mobile interior car detailing in Stratford ON — dashboard after | 1:1 |
| gallery-auto-2.webp | exterior wash — dark sedan reflective paint | Mobile exterior car detailing Stratford ON — sedan after | 1:1 |
| gallery-auto-3.webp | wheels detailed — polished alloys close-up | Wheel detailing in Stratford ON close-up | 1:1 |
| gallery-auto-4.webp | minivan interior post-detail | Minivan interior detailing in Stratford ON | 1:1 |
| gallery-auto-5.webp | engine bay detail | Engine bay detailing in Stratford ON | 1:1 |
| gallery-auto-6.webp | pickup truck post-detail | Mobile pickup truck detailing in Stratford ON | 1:1 |
| gallery-pc-1.webp | swirl marks removed before/after | Paint correction before after in Stratford ON — swirl removal | 1:1 |
| gallery-pc-2.webp | machine polisher on dark paint | Machine paint correction in Stratford ON | 1:1 |
| gallery-pc-3.webp | corrected paint sharp reflection | Paint correction gloss in Stratford ON close-up | 1:1 |
| gallery-pc-4.webp | scratch removal panel | Scratch removal Stratford ON before and after | 1:1 |
| gallery-pc-5.webp | classic car / show truck correction | Show truck paint correction in Perth County | 1:1 |
| gallery-pc-6.webp | boat paint correction | Boat paint correction in Stratford Ontario | 1:1 |
| gallery-cc-1.webp | water beading on coated paint | Ceramic coating water beading in Stratford ON | 1:1 |
| gallery-cc-2.webp | coating application with microfiber | Ceramic coating application in Stratford ON | 1:1 |
| gallery-cc-3.webp | reflective gloss post-coating | Ceramic coating gloss in Stratford ON | 1:1 |
| gallery-cc-4.webp | wheel ceramic coating close-up | Wheel ceramic coating in Stratford ON | 1:1 |
| gallery-cc-5.webp | full-vehicle coated sedan | Full vehicle ceramic coating in Perth County | 1:1 |
| gallery-cc-6.webp | glass ceramic sealant beading | Glass ceramic sealant in Stratford ON windshield | 1:1 |

## Build Notes for Charlie
- 18 image slots total — pull your best 6 per category from Google Photos.
- If you have fewer than 6 in a category, **never publish empty placeholders** — drop slots and reflow the grid to 3 or 6.
- Enable Wix lightbox click-to-enlarge on every thumbnail (visitor click rate doubles on gallery pages with lightbox).
- Each image MUST have its alt text entered in the Wix media library — do not skip this. Image alts are the #1 SEO win on this page.
- Use `.webp` format where Wix allows for faster load on mobile.
