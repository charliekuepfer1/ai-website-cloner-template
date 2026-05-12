# Premier Detailing v1 — Build Index

> Master index for the v1 Wix build. Charlie works page-by-page in the order below. Every page mirrors the homepage 1:1 in design — only content swaps.

## Page Map
| # | Page | URL slug | Primary keyword | Schema | Status |
|---|---|---|---|---|---|
| 1 | Auto Detailing | `/auto-detailing` | car detailing in Stratford ON | Service + Breadcrumb | Ready to build |
| 2 | Paint Correction | `/paint-correction` | paint correction Stratford ON | Service + Breadcrumb | Ready to build |
| 3 | Ceramic Coating | `/ceramic-coating` | ceramic coating Stratford ON | Service + Breadcrumb | Ready to build |
| 4 | Contact | `/contact` | car detailing Stratford contact | LocalBusiness + Breadcrumb | Ready to build |
| 5 | About | `/about` | premier detailing Stratford | AboutPage + Breadcrumb | Ready to build |
| 6 | Reviews | `/reviews` | premier detailing reviews Stratford | LocalBusiness w/ Reviews + Breadcrumb | Ready to build |
| 7 | Gallery | `/gallery` | car detailing gallery Stratford | ImageGallery + Breadcrumb | Ready to build |
| 8 | St. Marys (service area) | `/mobile-detailing-st-marys` | mobile car detailing St. Marys ON | LocalBusiness + Breadcrumb | Ready to build |
| 9 | Mitchell (service area) | `/mobile-detailing-mitchell` | mobile car detailing Mitchell ON | LocalBusiness + Breadcrumb | Ready to build |
| 10 | Tavistock (service area) | `/mobile-detailing-tavistock` | mobile car detailing Tavistock ON | LocalBusiness + Breadcrumb | Ready to build |
| 11 | Listowel (service area) | `/mobile-detailing-listowel` | mobile car detailing Listowel ON | LocalBusiness w/ Review + Breadcrumb | Ready to build |
| 12 | New Hamburg (service area) | `/mobile-detailing-new-hamburg` | mobile car detailing New Hamburg ON | LocalBusiness + Breadcrumb | Ready to build |

**Homepage:** locked. Not in scope. Reference design only.
**Out of v1 scope:** Plans, Fleet Cleaning, Booking flow page, Milverton / Shakespeare / Sebringville / Wellesley / Mannheim service area pages (deferred to v2).

## Build Order (recommended — highest impact first)
1. `pages/auto-detailing.md` — highest traffic intent, build first
2. `pages/paint-correction.md`
3. `pages/ceramic-coating.md`
4. `pages/contact.md` — booking funnel
5. `pages/about.md` — trust signal
6. `pages/reviews.md`
7. `pages/gallery.md`
8. `pages/service-areas/st-marys.md`
9. `pages/service-areas/mitchell.md`
10. `pages/service-areas/tavistock.md`
11. `pages/service-areas/listowel.md`
12. `pages/service-areas/new-hamburg.md`

## Internal Link Graph

Each page links out as follows (at minimum):

| Source page | Outbound links |
|---|---|
| Auto Detailing | Paint Correction, Ceramic Coating, Contact + all 5 city pages (via Map block) |
| Paint Correction | Auto Detailing, Ceramic Coating, Contact + all 5 city pages |
| Ceramic Coating | Auto Detailing, Paint Correction, Contact + all 5 city pages |
| Contact | Auto Detailing, Paint Correction, Ceramic Coating + all 5 city pages |
| About | Auto Detailing, Paint Correction, Ceramic Coating, Reviews, Contact + all 5 city pages |
| Reviews | Auto Detailing, Contact + all 5 city pages |
| Gallery | Auto Detailing, Paint Correction, Ceramic Coating, Contact + all 5 city pages |
| St. Marys | All 3 service pages, Home, Contact, all 4 other city pages |
| Mitchell | All 3 service pages, Home, Contact, all 4 other city pages |
| Tavistock | All 3 service pages, Home, Contact, all 4 other city pages |
| Listowel | All 3 service pages, Home, Contact, all 4 other city pages |
| New Hamburg | All 3 service pages, Home, Contact, all 4 other city pages |

**Footer (sitewide)** links to all 11 cities (5 v1 city pages + Stratford home + 5 v2 cities listed as text-only "+ More").

## Sitewide Footer — Copy/Paste Ready

> Identical to the homepage footer. Lift directly from the homepage in Wix.

**Left column — Logo + tagline:**
- Premier Detailing logo (gold script + car silhouette)
- Tagline: *Premier Detailing takes care of your vehicle with expertise that protects your investment and restores showroom brilliance. Enjoy peace of mind with online booking with us.*
- Social icons (Facebook, Instagram, TikTok)

**Column 2 — CONTACT:**
- Premier Detailing
- (519) 778-1310 → `tel:+15197781310`
- premierdetail.stratford@gmail.com → `mailto:premierdetail.stratford@gmail.com`
- 77 Nile St, Stratford, ON N5A 4C6

**Column 3 — HOURS:**
- MON: Open 24 hours
- TUE: Open 24 hours
- WED: Open 24 hours
- THU: Open 24 hours
- FRI: Open 24 hours
- SAT: Open 24 hours
- SUN: Open 24 hours

**Column 4 — SERVICE AREAS:**
- [Stratford](/) 
- [St. Marys](/mobile-detailing-st-marys)
- [Mitchell](/mobile-detailing-mitchell)
- [Tavistock](/mobile-detailing-tavistock)
- [Listowel](/mobile-detailing-listowel)
- [New Hamburg](/mobile-detailing-new-hamburg)
- Milverton
- Shakespeare
- Sebringville
- Wellesley
- Mannheim
- + More

**Bottom bar:**
- Copyright © 2026 Premier Detailing. All Rights Reserved.
- [Privacy Policy](/privacy-policy)  ·  [Terms & Conditions](/terms)

## Sitewide Header — Copy/Paste Ready

**Logo (left):** Premier Detailing logo (links to `/`)

**Nav (center):**
- Auto Detailing → `/auto-detailing`
- Paint Correction → `/paint-correction`
- Ceramic Coating → `/ceramic-coating`
- Fleet Cleaning → *(deferred to v2 — hide or remove from nav for v1 launch)*
- Gallery → `/gallery`
- About → `/about`
- Reviews → `/reviews`

**Right:** BOOK ONLINE button (gold pill) → `[SQUARE_BOOKING_URL]`

**Social icons (far right):** Facebook, Instagram, TikTok

> ⚠️ The current homepage shows "Fleet Cleaning" in the nav. Since Fleet Cleaning is **deferred to v2**, either (a) hide that nav item for launch, or (b) leave it and have it link to `/contact` with a `?service=fleet` query param so quote-form leads still come through. Recommended: hide for v1.

## Sitewide Buttons — Global Wiring

- **BOOK ONLINE NOW / BOOK ONLINE** (filled black or gold pill, wherever it appears) → `[SQUARE_BOOKING_URL]` (replace with actual Square URL — sitewide Wix global button setting)
- **CALL NOW** → `tel:+15197781310`
- **START YOUR QUOTE** → `/contact` (or anchor `#quote-form` on the Contact page itself)

## Domain & Redirect Notes for Charlie

- The current live `premierdetailing.ca` is the **outdated old site**. After the new Wix site publishes, point the `premierdetailing.ca` DNS to the new Wix site (Wix → Settings → Domains → Connect Domain).
- Set up **301 redirects** in Wix for any high-traffic old URLs from the previous site → closest equivalent new page. Common candidates:
  - `/services` → `/auto-detailing`
  - `/auto-detail` → `/auto-detailing`
  - `/booking` → `[SQUARE_BOOKING_URL]` (or `/contact`)
  - `/contact-us` → `/contact`
- Once DNS propagates, verify in **Google Search Console** that the new property is verified and submit the regenerated sitemap.
- Confirm **Google Business Profile** address/hours/phone match the site exactly (mismatch is a top-3 cause of local pack demotions).
- Run **Google Rich Results Test** on each schema block before declaring launch complete (see `seo-checklist.md`).

## Build Decisions Carried Forward From Q&A

These apply to every page unless overridden in the page file's own "Build Decisions Auto-Made" section:

| Question | Decision |
|---|---|
| Q1. Primary keywords | Auto Detailing keyword set to "car detailing in Stratford ON" per Charlie's override. All other defaults applied. Every page title/H1 finishes with "Stratford, ON" (or "[City], ON" on service area pages). |
| Q2. Internal linking | Default 2-link minimum: Auto Detailing + Contact. Most pages exceed this. |
| Q3. Contact info | Phone, email, address, hours all confirmed. Hours: "Open 24 hours, all days" — synced sitewide and in schema. |
| Q4. BOOK ONLINE | External Square booking URL — set sitewide. Placeholder: `[SQUARE_BOOKING_URL]`. |
| Q5. Reviews page | Structured to mirror GBP layout. Live `share.google` URL NOT crawled per hard rules. 5 GBP review slots scaffolded for Charlie to paste in. |
| Q6. Gallery | Categorized layout (Auto / Paint Correction / Ceramic), 6 slots per category, 18 total. |
| Q7. About | Team-inclusive but brand-first. 4th season backstory included. Names of team members left as flag for Charlie to add. |
| Q8. Extra keywords | Perth County car detailing, mobile detailer near me, interior/exterior detailing Stratford, car wash Stratford ON woven into service-page body copy. |
| Q9. FAQ duplication | Auto Detailing page = homepage FAQs duplicated. Paint Correction + Ceramic Coating get unique FAQs. Every city page gets unique city-specific FAQ. |
| Q10. Service-specific FAQs | SEO-optimized defaults drafted per page. |
| Q11. Service area cities | All 5 confirmed: St. Marys, Mitchell, Tavistock, Listowel, New Hamburg. |
| Q12. City-specific local knowledge | All 5 city pages have unique, locally seeded body copy and FAQs using Charlie's neighborhood/industry inputs. |
| Q13. City-specific testimonials | Scott Cherrey (Listowel) placed on Listowel page Reviews block as Card 1. |

## After All Pages Published — Final Launch Steps

See `seo-checklist.md` for the full pre-publish and post-publish checklist.

Quick summary:
1. ✅ All 12 pages built, content pasted, schema injected
2. ✅ Image alts entered in Wix media library per each page's manifest
3. ✅ Square booking URL wired to sitewide BOOK ONLINE button
4. ✅ Quote form on Contact page tested end-to-end (mobile + desktop)
5. ✅ Mobile preview checked at 380px on every page
6. ✅ Google Rich Results test run on every schema block
7. ✅ Wix sitemap regenerated
8. ✅ DNS pointed `premierdetailing.ca` → new Wix site
9. ✅ Submit sitemap to Google Search Console
10. ✅ Confirm Google Business Profile matches site exactly
