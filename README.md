# Elite Mark Jewelry responsiveness and design review

Review date: 2026-12-02

## Scope and method

- Store reviewed: [elitemarkjewelry.myshopify.com](https://elitemarkjewelry.myshopify.com/)
- Design reference: [virabyani.com](https://virabyani.com/)
- Responsive viewports: mobile 390 x 844, tablet 768 x 1024, desktop 1440 x 900.
- Store page types checked at all three sizes: home, engagement-ring collection, engagement-ring product, cart, about, contact, blog index, and privacy policy.
- Additional common policy paths checked: refund, shipping, and terms of service.
- Reference pages reviewed for design: home and an engagement-ring product page. Menu, review, and footer content were also inspected.
- This is a browser-based review of representative templates, not an exhaustive audit of every URL, device, or browser.

## High-priority responsiveness finding

**Desktop scrolling is locked on the Shopify storefront in the inspected session.** At 1440 x 900, the `html` and `body` elements both reported `overflow: hidden`; attempting to scroll to y=1800 left `scrollY` at 0. The document stayed 900 px tall while the main content measured:

| Page | Main content height |
|---|---:|
| Home | 2,488 px |
| Engagement-ring collection | 4,762 px |
| Engagement-ring product | 4,025 px |
| Cart | 931 px |
| About | 2,820 px |
| Contact | 1,147 px |
| Blog index | 560 px |
| Privacy policy | 2,516 px |

This clips content below the viewport, making product browsing, details, and footer content inaccessible by normal scrolling on desktop. The same lock remained after reloading the home page.

The inspected storefront also displayed a Shopify **Preview mode / Exit preview** control. Confirm the issue on the published theme without preview tooling; if it reproduces there, remove the persistent desktop scroll lock and only lock page scrolling while an actual modal or drawer is open.

At mobile and tablet widths, no horizontal document overflow was measured on the sampled store pages. The reference home and product page also showed no horizontal document overflow at the tested sizes.

## About, contact, blog, and policies

| Page | Mobile (390 x 844) | Tablet (768 x 1024) | Desktop (1440 x 900) |
|---|---|---|---|
| About (`/pages/about`) | 200; no horizontal overflow | 200; no horizontal overflow | Scroll locked; main is 2,820 px |
| Contact (`/pages/contact`) | 200; no horizontal overflow | 200; no horizontal overflow | Scroll locked; main is 1,147 px |
| Blog index (`/blogs/news`) | 200; no horizontal overflow | 200; no horizontal overflow | Scroll locked; main is 560 px |
| Privacy policy (`/policies/privacy-policy`) | 200; no horizontal overflow | 200; no horizontal overflow | Scroll locked; main is 2,516 px |

The blog index currently displays one article, “How to Style Mismatched Earrings.” The privacy policy route loads successfully. Common Shopify paths `/policies/refund-policy`, `/policies/shipping-policy`, and `/policies/terms-of-service` returned 404 at all three viewport sizes. If these policies are intended to be available, publish them in Shopify and verify footer links point to the active policy URLs.

### Privacy-policy URL and font sizing

The requested `/privacy-policy` URL redirects to `/policies/privacy-policy` and returns 200.

The currently active styles apply these sizes:

| Text | Mobile (390 px) | Tablet (768 px) | Desktop (1440 px) |
|---|---|---|---|
| Page title (H1) | 48 px | 30 px | 38 px |
| Section heading (H2) | 36 px | 18 px | 21 px |
| Subheading (H3) | 16 px | 16 px | 16 px |
| Paragraphs and lists | 14 px | 16 px | 16 px |

The screenshot shows excessive vertical spacing around H2 headings. The updated [privacy-policy-responsive-overrides.css](./privacy-policy-responsive-overrides.css) uses fluid H1 sizing from 32 to 48 px and H2 sizing from 22 to 36 px; H3 stays 16 px and paragraph, list, and link text stays 14 px. It keeps the policy container at the full page width, reduces H2/H3 spacing, and adds scroll offset so section headings clear the sticky header.

The override was temporarily injected in the browser and verified at 390, 768, and 1440 px widths. At mobile, the H2-to-H3 gap decreased from 20 px to 8 px; the sticky header remained in place while scrolling. The override has not been published to Shopify. Desktop page scrolling remains separately locked in the inspected session, as noted above.

## About, contact, and blog heading consistency

Reviewed `/pages/about`, `/pages/contact`, `/blogs/news`, and `/blogs/news/how-to-style-mismatched-earrings` at 390 px mobile, 768 px tablet, and 1440 px desktop widths. All pages loaded and showed no horizontal document overflow at any tested width.

Before the heading override, fonts varied: About and Blog used a Caslon stack with a sans-serif fallback, Contact used Caslon with a serif fallback, and Blog Detail article subheadings used Poppins. Heading weights and title sizes also differed substantially. About's 36 px mobile feature headings wrapped to as much as 170 px tall.

The heading styles are now live in the About, Contact, Blog grid, and Blog article sections. At 390/768/1440 px, page titles render at 32/39.36/48 px in Caslon/Georgia/serif at weight 700. Section headings use the same family at weight 600; About feature headings render at 24/30.72/36 px, and Blog article body headings at 16 px. The mobile About feature heading height is 58 px, down from 170 px, and no horizontal overflow was observed at mobile, tablet, or desktop sizes.

## Design comparison

### Mega menu

**What to match**

- Virabyani groups engagement-ring discovery into useful routes such as design-your-own, starting with a setting or diamond, and shape/style choices. It makes a large catalogue navigable without relying only on a flat list.
- Elite Mark already has a comparable structure: engagement rings, wedding rings, diamonds, fine jewelry, and about, with subgroups for diamond shape, metal, and ring style. Keep this breadth and grouping.

**What to improve**

- Several menu leaf items on Elite Mark had `href="#"` during inspection (including style choices such as Solitaire and Hidden Halo, plus some wedding-ring choices). Point each selectable item to a real collection/filter or make non-clickable group labels visually distinct from links.
- Add the reference's clear “start here” paths and, where useful, a small visual/category feature in the menu. Keep the menu scannable rather than reproducing every link in one dense panel.
- Verify keyboard, touch, and hover operation at tablet/mobile breakpoints, including that opening and closing a menu restores page scrolling.

### Homepage sections

**What to match**

- Keep Elite Mark's editorial hero, category browsing, diamond-shape selector, and “Start With A Setting” entry point; these align well with the reference's visual-first shopping journey.
- Virabyani adds clear value and story sections, including “Priced with Honesty,” category/product features, custom design, craftsmanship, and “Why Virabyani?” Use that pattern to explain Elite Mark's own quality, sourcing, custom-design, and service benefits.

**What to improve**

- Extend Elite Mark's home flow beyond navigation and product grids with concise, brand-specific proof points and craftsmanship/custom-design storytelling.
- Make featured/bestseller sections and their product cards easy to reach and browse at narrow widths. Avoid copying time-sensitive sale messaging unless the promotion is current.

### Product pages

**What to match**

- The reference ring page gives a shopper an obvious configuration sequence (diamond shape, metal, ring size), clear price/discount context, delivery estimate, contact help, description/details, and related products.
- Elite Mark product pages already expose product imagery, metal variants, price, add-to-cart/buy-now actions, delivery information, descriptions, related products, and reassurance sections such as shipping/returns and warranty. Preserve these purchase essentials.

**What to improve**

- Make configuration order and selected options unmistakable, especially on engagement-ring products; keep price changes and required selections visible beside the purchase action.
- Ensure image galleries, variant controls, and add-to-cart actions remain usable without horizontal scrolling and do not become hidden behind sticky UI on phones.
- Bring delivery, returns, warranty, and support links close to the purchase decision, then keep longer education/details below.

### Reviews and trust

- The sampled Elite Mark product page showed an aggregate “4.9” and “2,211 reviews” with an AI summary. The sampled Virabyani product page showed “Customer Reviews” and an invitation to write a review, but no existing review for that product.
- Keep review content accurate and clearly label whether a rating is product-specific or store-wide. Do not copy the reference's review state or any review counts. Make the review count, rating, and jump-to-reviews action easy to find, and ensure the actual review list and submission flow work on mobile.

### Footer

**What to match**

- Virabyani's footer is grouped into useful customer-care, education, company, and contact areas. It offers concrete help options such as shipping/returns, warranty, guides, order status, chat, phone, email, and appointments.
- Elite Mark already has a newsletter, address, phone, account/quick links, and social links.

**What to improve**

- Add or surface relevant shipping/returns, warranty, FAQ/education, and order-support links so shoppers can resolve common questions without leaving the product page journey.
- Make contact actions direct and useful: during inspection, the footer's “Call Us” and “Email Us” links led to the contact page rather than a `tel:` number or `mailto:` address. Use direct links when those details are available.
- Reduce repeated “Contact us” destinations and make footer columns collapse cleanly on mobile.

## Recommended order

1. Verify and fix the desktop scroll lock on the published storefront.
2. Replace real menu-item placeholder links and test menu operation on touch and keyboard.
3. Improve product configuration and mobile purchase controls.
4. Strengthen homepage brand/trust storytelling and footer support links.
5. Validate review attribution and direct phone/email actions.
