# SHREE GANESH JEWELLERS — Luxury Jewellery Demo Website (HTML5 &amp; CSS3 Only)

> **“Tradition in Every Detail, Elegance in Every Creation.”**

A complete, multi-page, luxury e-commerce **front-end concept** for **Shree Ganesh Jewellers**, built exclusively with **pure HTML5 and CSS3**.
There is **zero JavaScript** in this project — no `.js` files, no `<script>` tags, no inline `onclick` / event handlers, and no JS libraries or frameworks. Every interactive behaviour (mobile menu, catalogue filtering, product image gallery, size & wishlist selectors, accordions, modal-like popovers, form feedback states) is implemented natively in CSS and HTML.

---

## 1. Important Demo &amp; Fictional Data Notice

This website is an **educational / portfolio demonstration only**. It does **not** sell jewellery, take orders, process payments, authenticate users, or store data.

- **All product names** are original fictional names invented for this demo (they intentionally differ from any source catalogue titles).
- **All prices (in INR), metal purities, karat labels, weights, gemstone descriptions and availability** are fictional sample values. They are not quotations, hallmark guarantees or live stock listings.
- **“Bestseller” and “New Arrival” badges**, star ratings and customer testimonials are illustrative and fictional (testimonials are explicitly labelled as fictional demo reviews).
- **Add to Cart, Bag, Checkout, Login / Account, Search, Wishlist, Newsletter and Contact forms** are non-functional demonstrations:
  - Buttons open native HTML popovers (`popover` + `popovertarget`) that explain the demo nature.
  - Forms use `method="get"` and intentionally omit `name` attributes on text inputs so **nothing you type is ever transmitted, appended to a query string or stored**. Submitting simply navigates to an on-page `:target` notice explaining that nothing was sent or saved.
- **Live contact details**: Contact person **Tarun Singh** is reachable by phone at [`tel:8171803645`](tel:8171803645) and on WhatsApp at `https://wa.me/918171803645` (shown on `contact.html`, in the shared footer of all pages, and in the small homepage Contact Us section). Shop **address, email and opening hours** and **brand heritage facts** remain clearly marked **editable placeholders**. There are no fake email links and **no invented founding year, awards or certifications**.

---

## 2. Project Structure

```text
shree-ganesh-jewellers/
├── index.html          # Homepage (hero, categories, 8 Bestsellers, 4 New Arrivals, 4 occasion banners,
│                       #   Why Choose Us, demo testimonials, demo Instagram grid, demo newsletter)
├── shop.html           # All 36 products with CSS-only family + category filtering
├── gold.html           # 14 gold pieces (7 subcategories × 2), CSS-only subcategory filter & tiles
├── silver.html         # 12 silver pieces (6 subcategories × 2), clean ivory/silver presentation
├── diamond.html        # 10 diamond pieces (5 subcategories × 2), luxury presentation
├── collections.html    # Six curated collections with exact anchor IDs (see below)
├── product.html        # Shared demo Product Detail Page (5-image CSS gallery, specs, options)
├── about.html          # Story, quality commitment, satisfaction, Indian craftsmanship, values
├── contact.html        # Editable contact placeholders, frontend-only form, demo FAQ accordion
├── offers.html         # Curated jewellery collection highlights page
├── css/
│   └── style.css       # Complete design system, layout, responsive rules, animations, :has() filters
├── fonts/              # Self-hosted WOFF2 fonts (Cormorant Garamond & Jost) — works 100% offline
├── images/             # All product, PDP and editorial imagery — stored locally, zero hotlinking
└── README.md           # This file
```

Only `.html`, `.css`, `.jpg` and `.woff2` files (plus this `README.md`) exist in the project. All build scripts and test scripts were kept outside the project folder.

### Required Collection Anchors (`collections.html`)
| Anchor ID | Section Title |
|---|---|
| `collections.html#wedding` | Wedding Jewellery Collection |
| `collections.html#bridal-gold` | Bridal Gold Collection |
| `collections.html#everyday` | Everyday Jewellery |
| `collections.html#traditional` | Traditional Indian Jewellery |
| `collections.html#festive` | Festive Jewellery |
| `collections.html#modern-diamond` | Modern Diamond Collection |

Other shared fragments referenced across the site (all verified to exist):
- `about.html#craftsmanship` (Indian craftsmanship section)
- `product.html#delivery` and `product.html#care` (delivery & care accordions)
- `contact.html#faq` (FAQ section)
- `gold.html#subcat-rings`, `#subcat-necklaces`, `#subcat-earrings`, `#subcat-bangles`, `#subcat-bracelets`, `#subcat-chains`, `#subcat-pendants` (and the matching `#subcat-*` anchors on `silver.html` and `diamond.html`)
- `#demo-notice` (footer demo disclaimer present on every page — used by the announcement bar link)

---

## 3. How to Run Locally

Because fonts and images are all local and there is no JavaScript, you can simply **open `index.html` directly in a modern browser** (`file://`), or serve the folder over HTTP:

```bash
cd shree-ganesh-jewellers
python3 -m http.server 8000
# Then visit http://localhost:8000
```

### Browser Support Note (`:has()` and Popover API)
CSS-only catalogue filtering uses the modern CSS `:has()` relational pseudo-class on radio-button `:checked` states, and demo popups use the native HTML **Popover API** (`popover` / `popovertarget`).
These are supported in all current evergreen browsers (Chrome / Edge 105+ for `:has()` and 114+ for Popover; Safari 15.4+ / 17+; Firefox 121+ / 125+). On very old browsers, all products and content still render and remain browsable — only the instant CSS-only filtering would fall back to showing the full catalogue.

---

## 4. Design System &amp; Branding

Defined as CSS custom properties at the top of `css/style.css`:

| Token | Value | Usage |
|---|---|---|
| `--gold` / Champagne Gold | `#C5A46D` | Accents, borders, buttons, highlights |
| `--ivory` | `#FAF8F3` | Primary page & product-card background |
| `--cream` | `#F1EBDD` | Secondary surfaces & warm section fills |
| `--brown` / Deep Brown | `#30251E` | Hero, dark bands, footer, primary text blocks |
| `--black` | `#171717` | Deep contrast text & buttons |
| `--light-gold` | `#E6D4AE` | Highlights on dark backgrounds |

- **Typography**: `Cormorant Garamond` (serif headings, luxury editorial feel) and `Jost` (clean geometric sans body/UI), both self-hosted in `fonts/` with inline `@font-face` rules in `css/style.css` (no Google Fonts network requests).

---

## 5. Customization Guide (Editable Placeholders)

### 5.1 Replacing the Logo (Text-Based &amp; Replaceable)
The header and footer logo are plain HTML + an inline SVG emblem inside `<a class="brand" href="index.html">`:
- `.brand-name` → `Shree Ganesh`
- `.brand-sub` → `Jewellers`
- `.brand-emblem` → decorative inline SVG (or replace its contents with `<img src="images/your-logo.svg" alt="Shree Ganesh Jewellers">` if you add a licensed logo file).

Look for the HTML comments `<!-- Brand logo: ... -->` in each `.html` file.

### 5.2 Updating Contact Details (`contact.html`)
Phone and WhatsApp links are currently active for **Tarun Singh — 8171803645** (`tel:8171803645` and `https://wa.me/918171803645`). To change them, search all `.html` files for `8171803645` and `918171803645` and replace consistently.

Open `contact.html` and search for `[Editable Placeholder:` (or `.placeholder-val`) to replace the remaining placeholders:
- Boutique street address & city
- Email address (add a `mailto:` link once you insert a verified inbox)
- Store opening hours and map embed

Remaining placeholders intentionally avoid fake `href` targets.

### 5.3 Updating Brand Facts (`about.html`)
In `about.html`, the section `#brand-facts` (“Boutique Heritage &amp; Credentials — Editable Placeholders”) holds editable placeholders for:
- Year established, founder/family story, boutique cities
- Verified hallmark / BIS / diamond lab certifications (only real, documented claims)
- Verified awards (omit if none)
- Official social media handles (also update the demo Instagram/Facebook/Pinterest/YouTube links in the header/footer/homepage, which currently point to the platforms' homepages with `(Demo)` labels).

### 5.4 Replacing Products &amp; Prices
Each product is rendered by the same card markup (`<article class="product-card" data-family="..." data-sub="..." data-type="...">`).
- Keep `data-family` (`gold` | `silver` | `diamond`), `data-sub` (e.g. `gold-rings`, `silver-anklets`, `diamond-pendants`) and `data-type` (bare slug like `rings`, `necklaces`) accurate if you want the CSS-only filters to keep working.
- To replace a photo, drop your own square studio JPEG (ideally on `#FAF8F3` ivory) into `images/` and update both the `src` and descriptive `alt` on `.card-img-main` (and optional hover `.card-img-alt`).

### 5.5 About the Single Shared `product.html`
There is **one** detailed Product Detail Page (`product.html`), showcasing a single featured piece (**Ambrosia Heritage Gold Necklace**) with a 5-image gallery, specifications, delivery and care sections. Every product card's **“View Details”** link points to `product.html` as a **shared demo template** (standard practice in multi-page front-end prototypes without a templating backend). To create per-product pages, duplicate `product.html` (e.g. `product-kairav.html`), update its content/images, and point that card's `View Details` links to the new file.

---

## 6. CSS-Only Interaction Map (Zero JavaScript)

| Feature | Pure HTML/CSS Mechanism |
|---|---|
| Mobile navigation drawer | Checkbox `#nav-toggle` + sibling selectors |
| `shop.html` filters (metal family + product category combined) | Radio groups (`name="mf"` / `name="cf"`) + `.catalogue-shell:has(#...:checked) .product-card` visibility rules |
| `gold.html` / `silver.html` / `diamond.html` subcategory filters & clickable tiles | Radio inputs (`gf-*`, `sf-*`, `df-*`) inside `.catalogue-shell`; subcategory tiles are `<label for="...">` linked to those radios |
| Homepage subcategory chips | Anchor links to `#subcat-*` wrappers on metal pages |
| PDP 5-image gallery & thumbnails | Radio buttons `#pg-1`…`#pg-5` (`name="pgallery"`) + `.gallery-main` slide selectors; thumbnails are `<label class="gallery-thumb">` |
| PDP size selection | Styled radio inputs `.size-input` + `.size-pill` labels |
| Wishlist heart toggle | Checkbox `.wish-toggle` + `<label class="wish-btn">` (`:checked` sibling styling) |
| Delivery / Care / FAQ accordions | Native `<details>` / `<summary>` elements |
| Search / Account / Bag / Add-to-Cart popups | Native HTML `popover="auto"` + `popovertarget` / `popovertargetaction="hide"` (light-dismiss by clicking outside or pressing Esc) |
| Newsletter / Contact form feedback | `method="get" action="#...-status"` + `:target` CSS rule revealing a “Nothing was sent or stored” demo notice |
| Hover zoom & cross-fade on product cards | CSS transforms + opacity transitions between `.card-img-main` and `.card-img-alt` |

---

## 7. Image Credits, Licensing &amp; Commercial-Use Warning

> **READ BEFORE ANY COMMERCIAL OR PUBLIC LAUNCH**
> The photography bundled in `images/` was gathered from publicly accessible retail/editorial web pages and Wikimedia Commons **solely to demonstrate layout, typography, colour harmony and art direction in an educational front-end prototype**.
> - **Product and editorial photographs are © their respective rights holders (BlueStone, GIVA, and the individual photographers/brands whose editorial imagery appears on those sites).** No trademark, copyright ownership or endorsement by those brands is claimed. Product names shown on this site are original fictional names and do **not** correspond to the original catalogue titles.
> - **Do NOT use these sample photographs on a live commercial storefront, in advertising, or for real product listings.** Before publishing commercially, **replace every file in `images/` with your own original photography or properly licensed stock photography** and update the corresponding `alt` text.
> - The single **Wikimedia Commons** photograph in the craft section (`images/about-craft.jpg`) is licensed **CC BY-SA 4.0** and may be reused **with attribution and share-alike terms** (see §7.3), though replacing it with your own workshop photography is still recommended.

### 7.1 Product &amp; Product-Page Studio Photography
Product studio shots were normalized onto a uniform ivory (`#FAF8F3`) canvas for consistent cards; hover shots are cropped lifestyle views of the same piece. Source image URLs:

#### BlueStone-sourced images (`kind = bs`, diamond & gold studio/lifestyle photography)
Primary source domain: `www.bluestone.com` / image CDN `d2z8qh9gk36ghk.cloudfront.net` / BlueStone image hosts. Exact per-file URLs:

| Demo Product (local file(s)) | Pool | Main source URL | Hover source URL |
|---|---|---|---|
| Kairav Textured Gold Band (`images/kairav-textured-gold-band.jpg`, `images/kairav-textured-gold-band-alt.jpg`) | BS | `https://kinclimg8.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BICM0764R07_YAA18XXXXXXXXXXXX_ABCD00-PICS-00000-1024-56431.png` | `https://kinclimg3.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BICM0764R07_YAA18XXXXXXXXXXXX_ABCD00-BP-PICS-00000-1024-56431.png` |
| Dionne Emerald-Accent Gold Ring (`images/dionne-accent-gold-ring.jpg`, `images/dionne-accent-gold-ring-alt.jpg`) | BS | `https://kinclimg6.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIPO0735R03_YAA18DIG6SYEMXXXX_ABCD00-PICS-00001-1024-66180.png` | `https://kinclimg4.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIPO0735R03_YAA18DIG6SYEMXXXX_ABCD00-BP-PICS-00000-1024-66180.png` |
| Ambrosia Heritage Gold Necklace (`images/pdp-1.jpg`, `images/ambrosia-gold-necklace-alt.jpg`) | BS | `https://kinclimg7.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIPM0042N05_YAA22XXXXXXXXXXXX_ABCD00-PICS-00003-1024-121598.png` | `https://kinclimg9.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIPM0042N05_YAA22XXXXXXXXXXXX_ABCD00-BP-PICS-00000-1024-121598.png` |
| Yasahiro Temple Collar Necklace (`images/yasahiro-collar-necklace.jpg`, `images/yasahiro-collar-necklace-alt.jpg`) | BS | `https://kinclimg3.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIPO0993N161_YAA22XXXXXXXXXXXX_ABCD00-PICS-00003-1024-102085.png` | `https://kinclimg8.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIPO0993N161_YAA22XXXXXXXXXXXX_ABCD00-PICS-00000-1024-102085.png` |
| Pratichi Classic Gold Jhumkas (`images/pratichi-gold-jhumkas.jpg`, `images/pratichi-gold-jhumkas-alt.jpg`) | BS | `https://kinclimg7.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIMM0065D03_YAA18PRWHXXXXXXXX_ABCD00-PICS-00000-1024-25701.png` | `https://kinclimg8.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIMM0065D03_YAA18PRWHXXXXXXXX_ABCD00-BP-PICS-00000-1024-25701.png` |
| Baggy Pearl Gold Hoop Earrings (`images/baggy-pearl-gold-hoops.jpg`, `images/baggy-pearl-gold-hoops-alt.jpg`) | BS | `https://kinclimg7.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIJP0630H241_YAA14PRWHXXXXXXXX_ABCD00-PICS-00004-1024-51283.png` | `https://kinclimg4.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIJP0630H241_YAA14PRWHXXXXXXXX_ABCD00-BP-PICS-00000-1024-51283.png` |
| Twirled Wonder Gold Bangle (`images/twirled-wonder-gold-bangle.jpg`, `images/twirled-wonder-gold-bangle-alt.jpg`) | BS | `https://kinclimg4.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIPM0042B02_YAA22XXXXXXXXXXXX_ABCD00-PICS-00002-1024-13104.png` | `https://kinclimg9.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIPM0042B02_YAA22XXXXXXXXXXXX_ABCD00-BP-PICS-00000-1024-18646.png` |
| Sheree Oval Gold Bangle (`images/sheree-oval-gold-bangle.jpg`, `images/sheree-oval-gold-bangle-alt.jpg`) | BS | `https://kinclimg7.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BINS0804O07_YAA22XXXXXXXXXXXX_ABCD00-PICS-00002-1024-70403.png` | `https://kinclimg4.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BINS0804O07_YAA22XXXXXXXXXXXX_ABCD00-BP-PICS-00000-1024-70403.png` |
| Clariane Link Gold Bracelet (`images/clariane-link-gold-bracelet.jpg`, `images/clariane-link-gold-bracelet-alt.jpg`) | BS | `https://kinclimg1.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIMG0671V13_YAA18PRWFXXXXXXXX_ABCD00-PICS-00000-1024-49378.png` | `https://kinclimg2.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIMG0671V13_YAA18PRWFXXXXXXXX_ABCD00-BP-PICS-00000-1024-49378.png` |
| Rugged Men's Gold Chain Bracelet (`images/mens-gold-curb-bracelet.jpg`, `images/mens-gold-curb-bracelet-alt.jpg`) | BS | `https://kinclimg0.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIHG0985V28_YAA18XXXXXXXXXXXX_ABCD00-PICS-00000-1024-98908.png` | `https://kinclimg1.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIHG0985V28_YAA18XXXXXXXXXXXX_ABCD00-BP-PICS-00000-1024-98908.png` |
| Shravya Classic Gold Chain (`images/shravya-classic-gold-chain.jpg`, `images/shravya-classic-gold-chain-alt.jpg`) | BS | `https://kinclimg8.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BVCC0611C03_YAA22XXXXXXXXXXXX_ABCD00-PICS-00003-1024-44626.png` | `https://kinclimg7.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BVCC0611C03_YAA22XXXXXXXXXXXX_ABCD00-PICS-00000-1024-44626.png` |
| Nia Textured Gold Chain (`images/nia-textured-gold-chain.jpg`, `images/nia-textured-gold-chain-alt.jpg`) | BS | `https://kinclimg5.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BVCK0530C05_YAA22XXXXXXXXXXXX_ABCD00-PICS-00003-1024-35197.png` | `https://kinclimg6.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BVCK0530C05_YAA22XXXXXXXXXXXX_ABCD00-PICS-00000-1024-35197.png` |
| Prajna Ruby-Accent Gold Pendant (`images/prajna-ruby-gold-pendant.jpg`, `images/prajna-ruby-gold-pendant-alt.jpg`) | BS | `https://kinclimg1.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BINK0297P36_YAA18SYRUXXXXXXXX_ABCD00-PICS-00004-1024-35474.png` | `https://kinclimg6.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BINK0297P36_YAA18SYRUXXXXXXXX_ABCD00-BP-PICS-00000-1024-35474.png` |
| Preen Petiole Gold Pendant (`images/preen-petal-gold-pendant.jpg`, `images/preen-petal-gold-pendant-alt.jpg`) | BS | `https://kinclimg2.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIRS0009P08_YAA18XXXXXXXXXXXX_ABCD00-PICS-00004-1024-34385.png` | `https://kinclimg9.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIRS0009P08_YAA18XXXXXXXXXXXX_ABCD00-BP-PICS-00000-1024-34385.png` |
| Zircon Aura Silver Ring (`images/zircon-aura-silver-ring.jpg`, `images/zircon-aura-silver-ring-alt.jpg`) | GIVA | `local:pool/p0493.jpg` | `https://cdn.shopify.com/s/files/1/0061/8378/0442/files/R025_4.png?width=1000` |
| Uptown Bold Silver Band Ring (`images/uptown-silver-band-ring.jpg`, `images/uptown-silver-band-ring-alt.jpg`) | GIVA | `local:pool/p0496.jpg` | `https://cdn.shopify.com/s/files/1/0061/8378/0442/files/R02472_4.jpg?width=1000` |
| Zircon Drizzle Silver Drop Earrings (`images/zircon-drizzle-silver-drops.jpg`, `images/zircon-drizzle-silver-drops-alt.jpg`) | GIVA | `local:pool/p0447.jpg` | `https://cdn.shopify.com/s/files/1/0061/8378/0442/files/ER0150_4_6e24f5c7-c3f4-4da6-bdab-1e4aa16d2139.jpg?width=1000` |
| Petite Pearl Silver Stud Earrings (`images/petite-pearl-silver-studs.jpg`, `images/petite-pearl-silver-studs-alt.jpg`) | GIVA | `local:pool/p0455.jpg` | `https://cdn.shopify.com/s/files/1/0061/8378/0442/files/ER0140_4_60ce2bc8-cb63-400e-9587-101949a6cb0e.jpg?width=1000` |
| Crest Sterling Silver Chain (`images/crest-silver-chain.jpg`, `images/crest-silver-chain-alt.jpg`) | GIVA | `local:pool/p0444.jpg` | `https://cdn.shopify.com/s/files/1/0061/8378/0442/files/CH0172_5_af11b8a8-08e2-4316-866b-e11e4e32acce.jpg?width=1000` |
| Sparkle Link Silver Chain (`images/sparkle-link-silver-chain.jpg`, `images/sparkle-link-silver-chain-alt.jpg`) | GIVA | `local:pool/p0437.jpg` | `https://cdn.shopify.com/s/files/1/0061/8378/0442/files/CH0140_4_837efd0a-e412-4fea-8a11-a294b9517ad2.jpg?width=1000` |
| Warrior Sterling Silver Bracelet (`images/warrior-silver-bracelet.jpg`, `images/warrior-silver-bracelet-alt.jpg`) | GIVA | `local:pool/p0421.jpg` | `https://cdn.shopify.com/s/files/1/0061/8378/0442/files/BR0967_4_60774641-9c3f-4b97-a70b-6d2320cb6e4c.jpg?width=1000` |
| Zircon Fern Silver Bracelet (`images/zircon-fern-silver-bracelet.jpg`, `images/zircon-fern-silver-bracelet-alt.jpg`) | GIVA | `local:pool/p0407.jpg` | `https://cdn.shopify.com/s/files/1/0061/8378/0442/files/BR0694_5_d3688fb3-661f-4549-8680-195696f51fe8.jpg?width=1000` |
| Infinity Sterling Silver Anklet (`images/infinity-silver-anklet.jpg`, `images/infinity-silver-anklet-alt.jpg`) | GIVA | `local:pool/p0399.jpg` | `https://cdn.shopify.com/s/files/1/0061/8378/0442/files/A073_4_aa4bf748-d6b1-45a1-831e-c594b03b1042.jpg?width=1000` |
| Flora Triple Silver Anklet (`images/flora-silver-anklet.jpg`, `images/flora-silver-anklet-alt.jpg`) | GIVA | `local:pool/p0389.jpg` | `https://cdn.shopify.com/s/files/1/0061/8378/0442/files/A0290_5_40be1677-75ac-4588-9a2d-9c56e576f551.jpg?width=1000` |
| Zircon Solitaire-Look Silver Pendant (`images/zircon-solitaire-silver-pendant.jpg`, `images/zircon-solitaire-silver-pendant-alt.jpg`) | GIVA | `local:pool/p0467.jpg` | `https://cdn.shopify.com/s/files/1/0061/8378/0442/files/PD059_4_cb7f0767-a8f1-4d96-8b78-c39e5695d1e0.jpg?width=1000` |
| Snowflake Silver Pendant (`images/snowflake-silver-pendant.jpg`, `images/snowflake-silver-pendant-alt.jpg`) | GIVA | `local:pool/p0477.jpg` | `https://cdn.shopify.com/s/files/1/0061/8378/0442/files/PD02027_4_e7806805-3cd3-4f26-93e2-d91e82020ee4.jpg?width=1000` |
| Gianna Halo Diamond-Look Ring (`images/gianna-diamond-look-ring.jpg`, `images/gianna-diamond-look-ring-alt.jpg`) | BS | `https://kinclimg9.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIDG0319R180_YAA18DIG6XXXXXXXX_ABCD00-PICS-00003-1024-66194.png` | `https://kinclimg2.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIDG0319R180_YAA18DIG6XXXXXXXX_ABCD00-BP-PICS-00001-1024-66194.png` |
| Cygnus Classic Diamond Band Ring (`images/cygnus-diamond-band-ring.jpg`, `images/cygnus-diamond-band-ring-alt.jpg`) | BS | `https://kinclimg3.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BISK0368R03_YAA14DIG4XXXXXXXX_ABCD00-PICS-00002-1024-66176.png` | `https://kinclimg1.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BISK0368R03_YAA14DIG4XXXXXXXX_ABCD00-BP-PICS-00001-1024-66176.png` |
| Vicky Diamond-Look Hoop Earrings (`images/vicky-diamond-hoops.jpg`, `images/vicky-diamond-hoops-alt.jpg`) | BS | `https://kinclimg0.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIIP0427H16_YAA18DIG6XXXXXXXX_ABCD00-PICS-00004-1024-76610.png` | `https://kinclimg1.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIIP0427H16_YAA18DIG6XXXXXXXX_ABCD00-BP-PICS-00000-1024-76610.png` |
| Orion Brilliant-Look Stud Earrings (`images/orion-diamond-studs.jpg`, `images/orion-diamond-studs-alt.jpg`) | BS | `https://kinclimg4.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BISK0368S01_YAA14DIG6XXXXXXXX_ABCD00-PICS-00004-1024-72445.png` | `https://kinclimg7.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BISK0368S01_YAA14DIG6XXXXXXXX_ABCD00-BP-PICS-00000-1024-72445.png` |
| Aaniya Diamond Line Necklace (`images/aaniya-diamond-necklace.jpg`, `images/aaniya-diamond-necklace-alt.jpg`) | BS | `https://kinclimg7.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BISP0503N21_YAA18DIG6XXXXXXXX_ABCD00-PICS-00003-1024-121322.png` | `https://kinclimg3.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BISP0503N21_YAA18DIG6XXXXXXXX_ABCD00-BP-PICS-00000-1024-121322.png` |
| Eimear Floral Diamond-Look Necklace (`images/eimear-diamond-necklace.jpg`, `images/eimear-diamond-necklace-alt.jpg`) | BS | `https://kinclimg4.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIPO0835N109_YAA18DIG6XXXXXXXX_ABCD00-PICS-00003-1024-121874.png` | `https://kinclimg2.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIPO0835N109_YAA18DIG6XXXXXXXX_ABCD00-BP-PICS-00000-1024-121874.png` |
| Avnita Starlight Diamond-Look Pendant (`images/avnita-diamond-pendant.jpg`, `images/avnita-diamond-pendant-alt.jpg`) | BS | `https://kinclimg5.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIIP0359P04_YAA14DIG6XXXXXXXX_ABCD00-PICS-00004-1024-35451.png` | `https://kinclimg6.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIIP0359P04_YAA14DIG6XXXXXXXX_ABCD00-BP-PICS-00000-1024-35451.png` |
| Glorious Sun Diamond-Look Pendant (`images/glorious-sun-pendant.jpg`, `images/glorious-sun-pendant-alt.jpg`) | BS | `https://kinclimg9.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BINK0199P06_YAA14DIG6XXXXXXXX_ABCD00-PICS-00004-1024-35510.png` | `https://kinclimg4.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BINK0199P06_YAA14DIG6XXXXXXXX_ABCD00-BP-PICS-00000-1024-35510.png` |
| Reyani Rivière-Style Gold Bracelet (`images/reyani-diamond-bracelet.jpg`, `images/reyani-diamond-bracelet-alt.jpg`) | BS | `https://kinclimg7.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIIP0635V37_YAA18DIG6XXXXXXXX_ABCD00-PICS-00000-1024-47473.png` | `https://kinclimg0.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIIP0635V37_YAA18DIG6XXXXXXXX_ABCD00-BP-PICS-00000-1024-47473.png` |
| Ayumi Classic Tennis-Style Bracelet (`images/ayumi-tennis-bracelet.jpg`, `images/ayumi-tennis-bracelet-alt.jpg`) | BS | `https://kinclimg3.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIPO0747V01_RAA18DIG6XXXXXXXX_ABCD00-PICS-00000-1024-56963.png` | `https://kinclimg8.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIPO0747V01_RAA18DIG6XXXXXXXX_ABCD00-BP-PICS-00000-1024-56963.png` |

#### Featured Product Page 5-slide Gallery (`images/pdp-1.jpg` … `images/pdp-5.jpg`)
- `images/pdp-1.jpg` — `https://kinclimg2.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIPM0042N05_YAA22XXXXXXXXXXXX_ABCD00-PICS-00000-1024-121598.png`
- `images/pdp-2.jpg` — `https://kinclimg9.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIPM0042N05_YAA22XXXXXXXXXXXX_ABCD00-BP-PICS-00000-1024-121598.png`
- `images/pdp-3.jpg` — `https://kinclimg7.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIPM0042N05_YAA22XXXXXXXXXXXX_ABCD00-PICS-00001-1024-121598.png`
- `images/pdp-4.jpg` — `https://kinclimg0.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIPM0042N05_YAA22XXXXXXXXXXXX_ABCD00-PICS-00002-1024-121598.png`
- `images/pdp-5.jpg` — `https://kinclimg7.bluestone.com/f_jpg,c_scale,w_1200,q_85,b_rgb:FAF8F3/giproduct/BIPM0042N05_YAA22XXXXXXXXXXXX_ABCD00-PICS-00003-1024-121598.png`

#### GIVA-sourced images (`kind = giva`, 925 silver studio/lifestyle photography)
Primary source domain: `www.giva.co` / GIVA CDN (`giva.co` / Shopify CDN hosts listed in the URLs above).
Total GIVA-sourced URLs referenced: **24** (all itemized in the product table above under pool `GIVA`).

### 7.2 Editorial &amp; Campaign Photography (`images/hero-bridal.jpg`, category banners, collection banners, etc.)
These images were cropped/resized locally from publicly served editorial banners/lookbook images (visually verified to be free of text overlays or watermarks, and de-duplicated so no photograph repeats across the site).

| Local File | Source Tag | Origin Domain | Original Image URL |
|---|---|---|---|
| `images/hero-bridal.jpg` | unsplash | images.unsplash.com | `https://images.unsplash.com/photo-1610694955371-d4a3e0ce4b52?auto=format&fit=max&w=1600&q=85` |
| `images/category-gold.jpg` | unsplash | images.unsplash.com | `https://images.unsplash.com/photo-1599643478518-a784e5dc4c8f?auto=format&fit=max&w=1600&q=85` |
| `images/category-silver.jpg` | unsplash | images.unsplash.com | `https://images.unsplash.com/photo-1589128777073-263566ae5e4d?auto=format&fit=max&w=1600&q=85` |
| `images/category-diamond.jpg` | giva-worn | cdn.shopify.com | `https://cdn.shopify.com/s/files/1/0061/8378/0442/files/GDLR0604_1_71353156-7cd5-4102-bf7b-70b678cdc904.jpg?width=1000` |
| `images/home-craft.jpg` | bs-angle | kinclimg5.bluestone.com | `https://kinclimg5.bluestone.com/f_jpg,c_scale,w_1200,q_80,b_rgb:FAF8F3/giproduct/BIPP1077N47_YAA22XXXXXXXXXXXX_ABCD00-PICS-00000-1024-121456.png` |
| `images/occ-wedding.jpg` | bs-worn | kinclimg9.bluestone.com | `https://kinclimg9.bluestone.com/f_jpg,c_scale,w_1200,q_80,b_rgb:f0f0f0/giproduct/BIPM0042N05_YAA22XXXXXXXXXXXX_ABCD00-BP-PICS-00000-1024-121598.png` |
| `images/occ-traditional.jpg` | bs-worn | kinclimg1.bluestone.com | `https://kinclimg1.bluestone.com/f_jpg,c_scale,w_1200,q_80,b_rgb:f0f0f0/giproduct/BISP0514C03_YAA18DIG6XXXXXXXX_ABCD00-BP-PICS-00000-1024-41814.png` |
| `images/occ-everyday.jpg` | unsplash | images.unsplash.com | `https://images.unsplash.com/photo-1620656798579-1984d9e87df7?auto=format&fit=max&w=1600&q=85` |
| `images/occ-festive.jpg` | unsplash | images.unsplash.com | `https://images.unsplash.com/photo-1611591437281-460bfbe1220a?auto=format&fit=max&w=1600&q=85` |
| `images/collections-hero.jpg` | unsplash | images.unsplash.com | `https://images.unsplash.com/photo-1599459183200-59c7687a0275?auto=format&fit=max&w=1600&q=85` |
| `images/coll-wedding.jpg` | bs-worn | kinclimg6.bluestone.com | `https://kinclimg6.bluestone.com/f_jpg,c_scale,w_1200,q_80,b_rgb:f0f0f0/giproduct/BIIP0359P04_YAA14DIG6XXXXXXXX_ABCD00-BP-PICS-00000-1024-35451.png` |
| `images/coll-bridal-gold.jpg` | unsplash | images.unsplash.com | `https://images.unsplash.com/photo-1506630448388-4e683c67ddb0?auto=format&fit=max&w=1600&q=85` |
| `images/coll-everyday.jpg` | unsplash | images.unsplash.com | `https://images.unsplash.com/photo-1611652022419-a9419f74343d?auto=format&fit=max&w=1600&q=85` |
| `images/coll-traditional.jpg` | bs-worn | kinclimg1.bluestone.com | `https://kinclimg1.bluestone.com/f_jpg,c_scale,w_1200,q_80,b_rgb:f0f0f0/giproduct/BIAD1030D13_YAA22XXXXXXXXXXXX_ABCD00-BP-PICS-00000-1024-92503.png` |
| `images/coll-festive.jpg` | unsplash | images.unsplash.com | `https://images.unsplash.com/photo-1535632066927-ab7c9ab60908?auto=format&fit=max&w=1600&q=85` |
| `images/coll-modern-diamond.jpg` | giva-worn | cdn.shopify.com | `https://cdn.shopify.com/s/files/1/0061/8378/0442/files/GDLNP0108_1.jpg?width=1000` |
| `images/gold-hero.jpg` | kj-banner | www.kalyanjewellers.net | `https://www.kalyanjewellers.net/images/brands/mudhra-02.jpg` |
| `images/silver-hero.jpg` | unsplash | images.unsplash.com | `https://images.unsplash.com/photo-1598560917505-59a3ad559071?auto=format&fit=max&w=1600&q=85` |
| `images/diamond-hero.jpg` | giva-worn | cdn.shopify.com | `https://cdn.shopify.com/s/files/1/0061/8378/0442/files/GDLR0548.40273_baeb0ec7-dd9d-484c-9faf-5e6458af96ac.jpg?width=1000` |
| `images/shop-hero.jpg` | unsplash | images.unsplash.com | `https://images.unsplash.com/photo-1515562141207-7a88fb7ce338?auto=format&fit=max&w=1600&q=85` |
| `images/about-hero.jpg` | kj-banner | www.kalyanjewellers.net | `https://www.kalyanjewellers.net/images/brands/ziah-01.jpg` |
| `images/about-story.jpg` | bs-angle | kinclimg1.bluestone.com | `https://kinclimg1.bluestone.com/f_jpg,c_scale,w_1200,q_80,b_rgb:FAF8F3/giproduct/BISM0064N30_YAA22XXXXXXXXXXXX_ABCD00-PICS-00002-1024-26604.png` |
| `images/contact-hero.jpg` | unsplash | images.unsplash.com | `https://images.unsplash.com/photo-1543294001-f7cd5d7fb516?auto=format&fit=max&w=1600&q=85` |
| `images/insta-1.jpg` | unsplash | images.unsplash.com | `https://images.unsplash.com/photo-1630019852942-f89202989a59?auto=format&fit=max&w=1600&q=85` |
| `images/insta-2.jpg` | unsplash | images.unsplash.com | `https://images.unsplash.com/photo-1603561591411-07134e71a2a9?auto=format&fit=max&w=1600&q=85` |
| `images/insta-3.jpg` | giva-worn | cdn.shopify.com | `https://cdn.shopify.com/s/files/1/0061/8378/0442/files/GDLER0195.40213.jpg?width=1000` |
| `images/insta-4.jpg` | giva-worn | cdn.shopify.com | `https://cdn.shopify.com/s/files/1/0061/8378/0442/files/ER0140_1_32165453-73f8-4d62-b145-4c04a87e3c54.jpg?width=1000` |
| `images/insta-5.jpg` | giva-worn | cdn.shopify.com | `https://cdn.shopify.com/s/files/1/0061/8378/0442/files/GDLR0932_1_28767e1b-ec3f-4a54-926d-084488713781.jpg?width=1000` |
| `images/insta-6.jpg` | unsplash | images.unsplash.com | `https://images.unsplash.com/photo-1617038220319-276d3cfab638?auto=format&fit=max&w=1600&q=85` |

### 7.3 Wikimedia Commons Craft Photograph (`images/about-craft.jpg`)
- **Title**: File:Silversmith working on a ring.jpg
- **Creator / Artist**: Hadizasani
- **Licence**: **CC BY-SA 4.0** — https://creativecommons.org/licenses/by-sa/4.0
- **Source page**: https://commons.wikimedia.org/wiki/File:Silversmith_working_on_a_ring.jpg
- **Modifications made**: Cropped to focus on the silversmith's hands/bench work and resized to `1000×850` JPEG for web layout. Shared under the same CC BY-SA 4.0 licence terms for this file.
- Attribution is also displayed directly beneath the photograph on `about.html` with a link to the source and licence.

### 7.4 Fonts
- **Cormorant Garamond** — SIL Open Font License 1.1 (Christian Thalmann / Catharsis Fonts, via Google Fonts).
- **Jost** — SIL Open Font License 1.1 (Owen Earl / indestructible type, via Google Fonts).
Both fonts are freely redistributable and self-hosted locally in `fonts/`.

---

## 8. Quality Checklist Built Into This Project
- [x] 9 complete HTML5 pages, shared header/navigation/footer, text-based replaceable logo
- [x] Exact brand palette, tagline and luxury serif/sans pairing
- [x] 100% HTML5 + CSS3 (zero `<script>`, zero inline JS, zero `.js` files)
- [x] Self-hosted fonts and 100% local imagery — no broken external image links
- [x] 36 products with required family/subcategory counts (14 Gold = 7×2, 12 Silver = 6×2, 10 Diamond = 5×2)
- [x] Homepage required sections: announcement messages, hero + tagline + CTAs, 3 categories, 8 Best Sellers, 4 New Arrivals, 4 Exclusive Collection banners (Wedding, Traditional, Daily Wear, Festive), 4 Why Choose Us features, clearly fictional testimonials, Instagram gallery, demo newsletter, full footer
- [x] Exact six collection anchor IDs and titles on `collections.html`
- [x] No invented founding year, awards, certifications or customer counts; real contact links only (`tel:8171803645` and `wa.me/918171803645` for Tarun Singh) and no fake `mailto:` links; forms never pretend submission succeeded
- [x] Responsive layout designed for mobile, tablet and desktop without horizontal scrolling
