# Pre-Publish SEO Checklist

For each page below, tick every box before pressing Publish in Wix.

---

## Per-page checklist (repeat for all 12 pages)

- [ ] **Title tag** pasted in Wix → Page Settings → SEO Basics (≤ 60 chars)
- [ ] **Meta description** pasted in Wix → Page Settings → SEO Basics (140–160 chars)
- [ ] **URL slug** matches spec exactly (lowercase, hyphenated)
- [ ] **H1** set correctly — ONLY ONE H1 per page
- [ ] **JSON-LD schema** pasted into Page Settings → Advanced SEO → Custom Code (Head)
- [ ] **All image alts** entered in Wix media library per the page's Image Manifest
- [ ] **All internal links** wired and clickable (test each link)
- [ ] **BOOK ONLINE / BOOK ONLINE NOW** button routed to `[SQUARE_BOOKING_URL]`
- [ ] **CALL NOW** button uses `tel:+15197781310`
- [ ] **START YOUR QUOTE** button routes to `/contact` (or `#quote-form` on Contact page)
- [ ] **Mobile preview** checked at 380px — no overflow, no broken stacks
- [ ] **Footer** matches sitewide spec
- [ ] **Header nav** matches sitewide spec (Fleet Cleaning hidden if not in v1)
- [ ] **Service area list** present and accurate

---

## Page-specific checks

### Auto Detailing (`/auto-detailing`)
- [ ] FAQ accordion contains all 8 homepage Q&As (duplicated per Q9)
- [ ] Hero H1: "Mobile Car Detailing in Stratford, ON"
- [ ] Reviews block uses 3 homepage testimonials
- [ ] Page links to Paint Correction + Ceramic Coating + all 5 city pages

### Paint Correction (`/paint-correction`)
- [ ] FAQ accordion contains the 8 paint-correction-specific Q&As (NOT homepage FAQs)
- [ ] Hero H1: "Paint Correction in Stratford, ON"
- [ ] Why Choose Us body links to `/ceramic-coating`
- [ ] FAQ "Should I Get Paint Correction Before Ceramic Coating" links to `/ceramic-coating`

### Ceramic Coating (`/ceramic-coating`)
- [ ] FAQ accordion contains the 8 ceramic-coating-specific Q&As (NOT homepage FAQs)
- [ ] Hero H1: "Ceramic Coating in Stratford, ON"
- [ ] Why Choose Us body links to `/paint-correction`
- [ ] FAQ "Do I Need Paint Correction Before Ceramic Coating" links to `/paint-correction`

### Contact (`/contact`)
- [ ] Quote form fields match spec EXACTLY (Full Name, Phone, Year/Make/Model, Vehicle Size dropdown, Service Address, Exterior Services checkboxes, Interior Services checkboxes, Notes textarea)
- [ ] Form submit email lands in `premierdetail.stratford@gmail.com` (test end-to-end before publish)
- [ ] Form has CAPTCHA / honeypot anti-spam
- [ ] Anchor `#quote-form` set on the form section so Hero CTA jumps to it
- [ ] Phone, email, address card all clickable (tel:, mailto:, maps)
- [ ] LocalBusiness schema includes correct lat/long for 77 Nile St, Stratford

### About (`/about`)
- [ ] AboutPage schema in head
- [ ] Team member names confirmed with Charlie before publish (KB, Anita, Brayden if used)
- [ ] Founded year confirmed before publish (only if printed on page)
- [ ] "Read more reviews" text link to `/reviews` below Reviews block

### Reviews (`/reviews`)
- [ ] `[GBP_AVG_RATING]` placeholder replaced with actual GBP rating
- [ ] `[GBP_REVIEW_COUNT]` placeholder replaced with actual GBP count
- [ ] `[GBP_REVIEW_LINK]` placeholder replaced with Google "leave a review" short link
- [ ] Schema `aggregateRating.reviewCount` matches GBP, not # of cards on page
- [ ] Empty review slot placeholders removed (only populated cards remain)

### Gallery (`/gallery`)
- [ ] All 18 image slots populated, OR slot count reduced to a multiple of 3 with no empty placeholders
- [ ] Every image has alt text matching the Image Manifest
- [ ] Lightbox click-to-enlarge enabled on every thumbnail
- [ ] Category section links present (Auto Detailing / Paint Correction / Ceramic Coating intro lines link to service pages)

### St. Marys (`/mobile-detailing-st-marys`)
- [ ] Embedded Google Map centered on St. Marys, ON (not Stratford)
- [ ] Body copy mentions: Stonetown, Queen St, Water St, Emily St, Grand Trunk Trail, Thames River corridor (at least 3 of these)
- [ ] H1: "Mobile Car Detailing in St. Marys, ON"
- [ ] City-specific FAQ (not homepage FAQ) in accordion

### Mitchell (`/mobile-detailing-mitchell`)
- [ ] Embedded Google Map centered on Mitchell, ON
- [ ] Body copy mentions: Highway 8/23 intersection, Ontario Rd, Huron Rd, West Perth, agriculture/farm context (at least 3)
- [ ] H1: "Mobile Car Detailing in Mitchell, ON"
- [ ] City-specific FAQ (farm truck angle) in accordion

### Tavistock (`/mobile-detailing-tavistock`)
- [ ] Embedded Google Map centered on Tavistock, ON
- [ ] Body copy mentions: Woodstock St, Hope St, Perth/Oxford county line, village framing (at least 3)
- [ ] H1: "Mobile Car Detailing in Tavistock, ON"
- [ ] Schema correctly lists Oxford County (or Perth, per Charlie's preference — confirm before publish)
- [ ] City-specific FAQ in accordion

### Listowel (`/mobile-detailing-listowel`)
- [ ] Embedded Google Map centered on Listowel, ON
- [ ] Body copy mentions: Main Street (Hwy 86), Wallace Ave, North Perth, fastest-growing community (at least 3)
- [ ] H1: "Mobile Car Detailing in Listowel, ON"
- [ ] **Scott Cherrey testimonial is Card 1 in Reviews block**
- [ ] Schema includes Scott Cherrey review object
- [ ] City-specific FAQ (show truck / classic car angle) in accordion

### New Hamburg (`/mobile-detailing-new-hamburg`)
- [ ] Embedded Google Map centered on New Hamburg, ON
- [ ] Body copy mentions: Peel St, Huron St, Nith River, Wilmot Township, KW proximity, 50ft waterwheel (at least 3)
- [ ] H1: "Mobile Car Detailing in New Hamburg, ON"
- [ ] Schema lists Region of Waterloo (not Perth County) — New Hamburg is in Wilmot Township
- [ ] City-specific FAQ (KW commuter angle) in accordion

---

## Sitewide checks

- [ ] **Header nav** identical across all 12 pages (Fleet Cleaning hidden or routed)
- [ ] **Footer** identical across all 12 pages
- [ ] **Logo** in header links to `/`
- [ ] **Square BOOK ONLINE URL** set sitewide (all BOOK ONLINE buttons inherit)
- [ ] **Phone number** consistent everywhere: `(519) 778-1310`
- [ ] **Email** consistent everywhere: `premierdetail.stratford@gmail.com`
- [ ] **Address** consistent everywhere: `77 Nile St, Stratford ON N5A 4C6`
- [ ] **Hours** consistent everywhere: "Open 24 hours, all days"
- [ ] **No reference** to the old `premierdetailing.ca` content anywhere in the new build

---

## After all pages published — Launch Sequence

- [ ] **Wix sitemap regenerated** (Wix → Marketing & SEO → SEO Tools → Sitemap)
- [ ] **Sitemap submitted** to Google Search Console
- [ ] **DNS pointed** `premierdetailing.ca` → new Wix site (Wix → Settings → Domains → Connect)
- [ ] **301 redirects** set for any old high-traffic URLs:
  - `/services` → `/auto-detailing`
  - `/auto-detail` → `/auto-detailing`
  - `/booking` → `[SQUARE_BOOKING_URL]`
  - `/contact-us` → `/contact`
- [ ] **Google Business Profile** hours/services/phone/address synced 1:1 with sitewide claims
- [ ] **Old site content** fully replaced — no orphaned old pages still indexed (search `site:premierdetailing.ca` in Google to verify)
- [ ] **Google Rich Results Test** run on every schema block:
  - [ ] `/auto-detailing` — Service + Breadcrumb
  - [ ] `/paint-correction` — Service + Breadcrumb
  - [ ] `/ceramic-coating` — Service + Breadcrumb
  - [ ] `/contact` — LocalBusiness + Breadcrumb
  - [ ] `/about` — AboutPage + Breadcrumb
  - [ ] `/reviews` — LocalBusiness w/ Reviews + Breadcrumb
  - [ ] `/gallery` — ImageGallery + Breadcrumb
  - [ ] `/mobile-detailing-st-marys` — LocalBusiness + Breadcrumb
  - [ ] `/mobile-detailing-mitchell` — LocalBusiness + Breadcrumb
  - [ ] `/mobile-detailing-tavistock` — LocalBusiness + Breadcrumb
  - [ ] `/mobile-detailing-listowel` — LocalBusiness w/ Review + Breadcrumb
  - [ ] `/mobile-detailing-new-hamburg` — LocalBusiness + Breadcrumb
- [ ] **PageSpeed Insights** mobile score checked on `/` and `/auto-detailing` — fix any "Largest Contentful Paint" red flags (compress hero image, defer offscreen images)
- [ ] **Form submission test** — submit the Contact page quote form with a real email; verify it lands in `premierdetail.stratford@gmail.com`
- [ ] **Phone link test** — tap CALL NOW on a real iPhone and Android, confirm it opens the dialer with `5197781310`

---

## Day-after-launch checks (within 24 hours of go-live)

- [ ] Search `Premier Detailing Stratford` in Google — confirm new site appears, not old site
- [ ] Check Search Console for crawl errors (any 404s, redirect chains, blocked resources)
- [ ] Check Google Business Profile for any review prompts pending
- [ ] Spot-check 3 random pages from another device (someone else's phone) — confirm everything renders correctly

---

## Hours-flag reminder

The spec stated "Open 24 hours, all days" sitewide. If that's not literally true (e.g., you don't actually answer the phone at 3am):
- Update the homepage Hours block, footer Hours column, and `openingHoursSpecification` in every schema block to reflect real hours
- Update Google Business Profile to match
- A mismatch between site claims and GBP is one of Google's top-3 local-pack demotion signals
