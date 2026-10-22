# SEO

How the site is set up to rank on Google, and how to keep it that way.

**Goal:** show up at the top of Google Search and Google Maps for searches like *resort in Neral*, *resort near Matheran*, *resort near Karjat*, *weekend getaway from Mumbai / Pune*, *couple cottage*, *pool resort* and *group / corporate outing*.

No one can guarantee a #1 position. The site changes below are the foundation; reviews and the Google Business Profile matter just as much.

## What is in place

**Page title, description, headings**
- Title: *Seema's Resort Neral | Best Pool Resort & Cottages Near Matheran & Karjat*
- The meta description is repeated for WhatsApp, Facebook and Twitter previews.
- One `<h1>` (resort name + main keywords) and a keyword-rich `<h2>` for every section. Google reads these headings to understand the page, so they are written as searches people actually type.
- The `keywords` meta tag is still there but Google ignores it.

**Structured data** (code in `<head>` that tells Google the facts)
- Business type: Resort, Lodging and Restaurant
- Address, map position, phone, email, check-in and check-out times, amenities
- The 4 featured rooms with AP-plan and room-only prices in INR
- The 9 Google reviews shown on the page
- 11 FAQs (identical to the visible FAQ)

**Crawler-safe animations**
- Text is never hidden in the page's HTML or CSS. The fade-in effect is switched on by a script only for real browsers, so Googlebot sees everything at full visibility.
- Rule for editors: never add `opacity:0` or `display:none` to page content in the CSS.

**Images**
- Every photo has descriptive alt text ending in "at Seema's Resort Neral near Matheran & Karjat".
- `sitemap.xml` lists all 13 photos.

**Sitemap and robots**
- `sitemap.xml` has the home page, its `lastmod` date and the images. `robots.txt` allows all crawlers and points to the sitemap.

## Rules when you edit

1. **Rates:** change them in the room card *and* in the structured data in `<head>`.
2. **FAQs:** change the visible answer *and* the matching `FAQPage` text.
3. **Reviews:** add them in `#reviews` *and* in the structured data `review` list. Only add real Google reviews.
4. **Phone, email, address:** keep identical everywhere on the site and on the Google Business Profile.
5. **Headings:** keep them descriptive and keyword-rich. Keep exactly one `<h1>`.
6. **New photos:** compress (under 250 KB), write alt text, add to `sitemap.xml`.
7. After changes, update `lastmod` in `sitemap.xml`.

## After every deployment

1. Open https://www.seemaresort.in and check it looks right on phone and desktop.
2. In **Google Search Console**: URL Inspection → paste the home page URL → **Request indexing**.
3. Optional checks: Google's **Rich Results Test** (paste the URL) and **PageSpeed Insights**.

## Monthly routine

- Search Console: check **Pages** (indexing errors), **Performance** (which searches bring visitors) and **Sitemaps** (status "Success").
- Reply to every new Google review. Add the best ones to the site.
- Make sure rates, timings and phone numbers match the Google Business Profile.

## Off-site (important for ranking and Maps)

- **Google Business Profile:** same name, address and phone as the site, correct categories (Resort, Restaurant), many real photos, regular posts, replies to reviews.
- **Reviews:** ask happy guests for Google reviews after every stay.
- **Listings:** Justdial, Tripadvisor, MakeMyTrip, Booking.com, Agoda and Facebook, all with the same name, address and phone.
- **Links:** local travel blogs and Matheran / Karjat tourism pages linking to the site.
- **More pages:** separate pages for rooms, dining, weddings and events, and corporate outings and day picnics give Google more to rank.

## Open items

- Add a one-day picnic FAQ once package details and prices are final.
- Add the exact Dasturi Naka distance to the distance FAQ if wanted.
- Compress `D46.jpg` and `D48.jpg`.
- Delete `images/a`; rename `images/logo s.webp` (no spaces).
- Google generally does not show star ratings in search for reviews a business posts about itself, so the review markup is unlikely to add stars. It is harmless.

See the [[Change Log](https://claude.ai/chat/Change-Log)](Change-Log) for what changed and when.