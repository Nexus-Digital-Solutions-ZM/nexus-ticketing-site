# Changelog

All notable changes to the Nexus Ticketing marketing site. Each entry gives the problem (cause), the fix and the files.

## 2026-11-30: SEO optimisation

Requested by Simeon. Scope: the static marketing site only. The shop and back office (app.nexusticketing.online) are a separate app and are not changed here.

### Search snippet: title and description
- **Cause:** the page title was only "Nexus Ticketing", with no words about what the product is or where it works, and the description did not name the kinds of event.
- **Fix:** title is now "Nexus Ticketing | Event Ticketing and Gate Scanning in Zambia". The description names matches, concerts, conferences and festivals in Zambia and offline gate scanning.
- **Files:** `index.html`

### Canonical URL and robots meta
- **Cause:** no canonical link, so search engines had to guess the preferred address.
- **Fix:** canonical link added to the home page and the cookie policy; `robots` meta tag added to the home page (`index,follow,max-image-preview:large`).
- **Host used:** `https://nexusticketing.online/` (the address already used by the sitemap and `og:url`). See open items.
- **Files:** `index.html`, `cookies.html`

### Link previews (Open Graph and Twitter)
- **Cause:** `og:title` was just the brand name, there was no `og:locale` or image description, and Twitter cards had no title, description or image of their own.
- **Fix:** `og:title` matches the new title; added `og:locale` (`en_ZM`), `og:image:alt`, `twitter:title`, `twitter:description` and `twitter:image`.
- **Files:** `index.html`

### Structured data (JSON-LD)
- **Cause:** none, so search engines had only the visible text to understand the site.
- **Fix:** one JSON-LD block with three linked entries: Organization (Nexus Ticketing, parent Nexus Digital Solutions, Lusaka, area served Zambia, `hello@` address), WebSite, and SoftwareApplication (business application for web and Android). No prices, ratings, phone numbers or personal details are included.
- **Files:** `index.html`

### robots.txt and sitemap
- **Cause:** `robots.txt` did not point to the sitemap, and the sitemap's home page date was 2026-10-20 although the page has changed since.
- **Fix:** added the `Sitemap:` line; home page `lastmod` set to 2026-11-30.
- **Files:** `robots.txt`, `sitemap.xml`

### Page speed: Google Fonts
- **Cause:** the Courier Prime stylesheet blocked the first paint. It is only a fallback for devices without Courier New.
- **Fix:** the stylesheet now loads without blocking (`media="print"` switched to `all` on load), with a `<noscript>` fallback. The look is unchanged.
- **Files:** `index.html`

### Open items
- **Canonical host:** confirm whether `nexusticketing.online` or `www.nexusticketing.online` is the main address in Vercel (Settings, Domains). The other must redirect to it, and the canonical, `og:url`, JSON-LD, sitemap and `robots.txt` must use it. The Nexus Digital Solutions Work page links to the `www` address.
- **Page copy:** the H1 is the slogan and has no keyword wording such as "event ticketing in Zambia". Left as is, as the wording is the owners' decision.
- **Upcoming events row:** filled in by JavaScript from the shop, so search engines probably do not see it. Prerendering it, or linking to individual event pages, is a larger change.
- **Search Console:** submit `sitemap.xml` and request indexing for the home page once the canonical host is settled.
- **Not browser-tested:** checked by reading the code only. Validate the JSON-LD with Google's Rich Results Test and check the link preview before relying on it.

## Convention
Each change is documented here with its cause, fix and files, and committed separately so it can be tracked and reverted on its own.
