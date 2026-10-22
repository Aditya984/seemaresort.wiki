<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Updating Content</h1>
<h2>How to edit</h2>
<ol>
<li>Open <code>index.html</code> on GitHub and click the pencil icon (or edit it locally).</li>
<li>Make the change.</li>
<li>Commit to <code>main</code>. GitHub Pages republishes in a couple of minutes.</li>
<li>After major changes, update <code>lastmod</code> in <code>sitemap.xml</code>.</li>
<li>In Google Search Console, use <strong>URL Inspection → Request indexing</strong> for the home page.</li>
</ol>
<h2>Change this, also change that</h2>
<p>Some details live in more than one place. Update all of them together.</p>

If you change... | Also update...
-- | --
Phone number or email | WHATSAPP_NUMBER and RESORT_EMAIL in the script, every tel: and wa.me link, the structured data telephone and email, the contact section and footer
Room rates | the room card in #rooms and the matching Offer prices in the structured data, plus priceRange
A room name | the room card, its WhatsApp link text, the booking-form dropdown, the structured data, the image alt text
An FAQ | the visible FAQ in #faq and the FAQPage structured data (the text must match)
Pool timings, check-in slots, rules | the page text, the related FAQ answers, and structured data checkinTime / checkoutTime
Guest reviews | the cards in #reviews and the review list in the structured data (real Google reviews only)
Title or description | <title>, , and the og: and twitter: tags
Address | the contact section, map caption, structured data, and the Google Business Profile


<h2>Rules</h2>
<ul>
<li>Keep exactly one <code>&lt;h1&gt;</code>. Keep section headings descriptive and keyword-rich (see <a href="https://claude.ai/chat/SEO">SEO</a>).</li>
<li><strong>Never add <code>opacity:0</code>, <code>display:none</code> or <code>visibility:hidden</code> to page content in the CSS.</strong> Google must see all text. To animate a new block, add its selector to the <code>revealTargets</code> list in the script.</li>
<li>Meals are included <strong>only</strong> with the AP plan, never with room-only rates. Keep wording consistent everywhere.</li>
<li>Do not put prices or invented facts into FAQs or structured data that are not on the page.</li>
</ul>
<h2>Where things are in <code>index.html</code></h2>
<ul>
<li><code>&lt;head&gt;</code>: title, meta tags, motion flag script, structured data (resort + rooms + reviews, and FAQ)</li>
<li><code>&lt;style&gt;</code>: all CSS, in numbered sections</li>
<li><code>&lt;main&gt;</code>: hero, route strip, check-in slots, rooms, amenities, stays, good to know, gallery, reviews, booking, FAQ, terms</li>
<li>Bottom <code>&lt;script&gt;</code>: scroll reveal, header, mobile menu, booking form, carousels, reviews pop-up</li>
</ul>
<p>See the <a href="https://claude.ai/chat/Change-Log">Change Log</a> for recent changes.</p></body></html><!--EndFragment-->
</body>
</html># Updating Content

## How to edit

1. Open `index.html` on GitHub and click the pencil icon (or edit it locally).
2. Make the change.
3. Commit to `main`. GitHub Pages republishes in a couple of minutes.
4. After major changes, update `lastmod` in `sitemap.xml`.
5. In Google Search Console, use **URL Inspection → Request indexing** for the home page.

## Change this, also change that

Some details live in more than one place. Update all of them together.

| If you change... | Also update... |
|---|---|
| **Phone number or email** | `WHATSAPP_NUMBER` and `RESORT_EMAIL` in the script, every `tel:` and `wa.me` link, the structured data `telephone` and `email`, the contact section and footer |
| **Room rates** | the room card in `#rooms` **and** the matching `Offer` prices in the structured data, plus `priceRange` |
| **A room name** | the room card, its WhatsApp link text, the booking-form dropdown, the structured data, the image alt text |
| **An FAQ** | the visible FAQ in `#faq` **and** the `FAQPage` structured data (the text must match) |
| **Pool timings, check-in slots, rules** | the page text, the related FAQ answers, and structured data `checkinTime` / `checkoutTime` |
| **Guest reviews** | the cards in `#reviews` **and** the `review` list in the structured data (real Google reviews only) |
| **Title or description** | `<title>`, `<meta name="description">`, and the `og:` and `twitter:` tags |
| **Address** | the contact section, map caption, structured data, and the Google Business Profile |

## Rules

- Keep exactly one `<h1>`. Keep section headings descriptive and keyword-rich (see [[SEO](https://claude.ai/chat/SEO)](SEO)).
- **Never add `opacity:0`, `display:none` or `visibility:hidden` to page content in the CSS.** Google must see all text. To animate a new block, add its selector to the `revealTargets` list in the script.
- Meals are included **only** with the AP plan, never with room-only rates. Keep wording consistent everywhere.
- Do not put prices or invented facts into FAQs or structured data that are not on the page.

## Where things are in `index.html`

- `<head>`: title, meta tags, motion flag script, structured data (resort + rooms + reviews, and FAQ)
- `<style>`: all CSS, in numbered sections
- `<main>`: hero, route strip, check-in slots, rooms, amenities, stays, good to know, gallery, reviews, booking, FAQ, terms
- Bottom `<script>`: scroll reveal, header, mobile menu, booking form, carousels, reviews pop-up

See the [[Change Log](https://claude.ai/chat/Change-Log)](Change-Log) for recent changes.