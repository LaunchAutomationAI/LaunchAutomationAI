# Website redesign URL map

Keep public URLs that still serve the same purpose. When a page moves, record which new page serves the same need, test the old link and update internal links to point straight to the final URL.

## Find the pages that matter before you change them

Start with the current sitemap. Add landing pages that get search clicks, pages that lead to inquiries, and URLs linked by other websites. Include valuable PDFs and older pages that people still reach from bookmarks or external links. Record where each URL was found so you can explain why it is in the map.

## Copy this table

These are fictional examples. Keep your full URLs and actual results in the working copy.

| Old path | Why it matters | Decision | Expected public result | Observed result | Owner and check date |
| --- | --- | --- | --- | --- | --- |
| `/roof-repairs` | Search clicks and quote requests | Move to `/services/roof-repair` | One permanent redirect to a page that returns 200 | | |
| `/contact` | Site navigation and bookings | Keep current path | 200 at the original URL with the correct contact options | | |
| `/downloads/warranty.pdf` | Linked by a supplier | Move to `/resources/warranty.pdf` | One permanent redirect to the working PDF | | |
| `/spring-2019-offer` | Expired offer with no replacement | Retire | 404 or 410 | | |

## Verify the public result

1. Open the old address and record the complete redirect path. For moved pages, check that the final page answers the same customer need and loads.
2. Confirm the final HTML page declares its preferred URL and can be indexed. Update navigation, internal links and the sitemap to use the final addresses.
3. For revenue-driving pages, check that an inquiry or booking can still reach the correct owner using your agreed test process. Record the result separately from the URL check.
4. Inspect priority URLs in Search Console after launch. Record the live fetch result and the stored indexing status separately. Review search clicks for the most important landing pages over comparable date ranges.

See [Launch Automation's small business website launch checklist](https://launchautomation.ai/guides/small-business-website-launch-checklist?utm_source=github&utm_medium=referral&utm_campaign=public_resources&utm_content=redesign_url_map) for form, booking and mobile checks. See [Google Search Central's site move guidance](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes) for redirects, URL mapping and post-launch monitoring.
