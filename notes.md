# The Crafty Cookie — design concept notes (TSK-G2K125FK)

## Live demo
- Public link: https://maxepep233-lab.github.io/crafty-cookie-concept/
- Source ZIP: crafty-cookie-source.zip (index.html + this notes file)
- The page carries the required visible note "Unofficial design concept. Not
  affiliated with The Crafty Cookie.", a noindex/nofollow meta tag, collects no
  visitor data (no analytics, no forms that submit anywhere; the pickup planner
  only does date maths in the browser), and is responsive for phone and desktop.

## Sources used (all verified as the same business)
1. Bakesy storefront given in the brief: https://bakesy.shop/b/the-crafty-cookie
   (opened successfully, HTTP 200, no browser check encountered). Every menu
   name, note and price on the site is transcribed from this page, including:
   - 25 listed items (cakes, sheet cakes, barrel cakes, tiered cakes, bento
     boxes, number/letter cookie cake, smash cake, lemon blueberry, chocolate
     Oreo/candy cakes, wedge cake ~30 servings).
   - Customized sugar cookies: $50/dozen for 3 designs; +$5 for 2 more designs
     per dozen; +$5/dozen complicated designs; +$10/dozen rush under 2 weeks;
     save $5 on 3+ dozen; +4% credit-card payment.
   - Policies: $10 rush fee if not ordered 2 weeks ahead; non-refundable
     deposit within 48 hours or the app deletes the order; balance paid 1 week
     before pickup; pickup only at The Crafty Cookie, never delivery; pickup
     typically Friday, not open Saturday.
   - Baker bio: mother, wife, "Mimi", sugar artist, loves travel/outdoors.
2. WV Living, "Best of West Virginia 2025 — Regional Winners":
   https://wvliving.com/best-of-west-virginia-2025-regional-winners/
   Lists THE CRAFTY COOKIE, Mount Nebo, @thecraftycookie72 on FB, as the
   Mountain Lakes regional winner for Bakery. This is also the source for the
   Facebook handle; https://www.facebook.com/thecraftycookie72 returns HTTP 200.
3. The brief itself for business name and location (Mount Nebo, West Virginia).

All external links (Bakesy storefront, Facebook, WV Living) were checked live
and returned HTTP 200 on 30 Dec 2026. Order/availability buttons go to the
existing Bakesy storefront because per-product deep links were not exposed in
the accessible storefront text; no checkout, payments, database or admin was built.

## Design decisions and why they fit this bakery
- Palette: cream, cocoa, raspberry, sage and gold — warm home-kitchen tones with
  a mountain accent, instead of a generic pastel bakery template.
- A hand-drawn-style SVG vintage heart cake anchors the hero because vintage
  heart cakes are a named signature on the menu (6" and 8" listings); a dashed
  cookie mark and an Appalachian ridgeline strip tie the identity to Mount Nebo
  and the Mountain Lakes award.
- The menu is the centrepiece: filter chips (Signature / Sheet & party /
  Tiered / Cookies & bento), live search and price sort over the real 25-item
  catalog, with "Starting at" preserved exactly as listed.
- A gallery of the bakery's signature styles opens a detail dialog with price
  and an order button.
- A pickup-date planner turns the bakery's stated rules (order 2 weeks ahead,
  balance 1 week before, Friday pickup, closed Saturday, $10 rush fee) into a
  small interactive tool — the kind of thing an independent site can do that a
  storefront listing cannot, while Bakesy still runs ordering.
- FAQ answers only from stated policy; About uses only the baker's own bio
  words and the verified award. No testimonials were invented (none verified).
- Typography: Georgia serif display + rounded system sans; single static HTML
  file, no external fonts/scripts, so it loads fast on rural connections.

## Assets needing permission before commercial publication
- The business name, logo/brand identity and any real product/packaging photos
  from Bakesy or Facebook (none are reproduced here — all artwork on the demo
  is original SVG illustration created for this concept, clearly captioned as
  illustration, with links to the real photos).
- The baker's bio text and menu copy (paraphrased/quoted briefly for this demo).
- The WV Living award name/logo usage.
- The Facebook handle/link.

## Could not verify / left out on purpose
- Product photos and logo: not accessible in the storefront text extract, so
  original illustrations are used instead of hotlinking or guessing image URLs.
- Per-product Bakesy deep links and a separate availability-calendar URL: not
  exposed in the accessible text, so all order buttons go to the storefront.
- Instagram account: none verified for this business, so none is linked.
- Street address and phone: only low-confidence directory listings were found,
  and it is a home bakery, so only "Mount Nebo, West Virginia" is shown.
- Customer testimonials/reviews, opening hours beyond Friday pickup/Saturday
  closed, flavours list, allergen info: not verified, left out.
- Other bakeries share the name "The Crafty Cookie"; nothing from them was used.
