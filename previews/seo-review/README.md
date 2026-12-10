# Drywall SEO review: source reconciliation required

## Status
This branch contains an isolated estimator-guide prototype. It is not a full duplicate of the current live website and is not connected to the production build. Do not deploy this repository over the live marketing Worker until the source is reconciled.

Danny authorized point 2 and layout work only on a duplicate preview, with review before going live. The production calculator, sitemap, layout and application routes are unchanged by this branch.

## Why deployment is blocked
At base commit 4b9cbc7de47aa49ef56e6f58262dd7b1d4f49d77:
- scripts/prerender.js lists only /, /about, /services, /contact and /priceestimator.
- The live sitemap has 34 URLs, including dedicated service and service-area pages.
- wrangler.jsonc targets Worker "farley"; the live marketing Worker identified in Cloudflare is "farley-drywall-rebuild-review".
- The live Worker includes photo and quote-validation modules absent from this checkout.
- Root schema uses an older phone number and street address, unlike the current live service-area-business schema.

These are concrete differences, not evidence that current production should be replaced. Aaron needs to identify the source commit/folder used for farley-drywall-rebuild-review, or import that maintained source into this repository first.

## Reviewing the prototype
Open previews/seo-review/estimate-guide.html locally. It is a self-contained HTML file with responsive styling, expandable answers and inert demonstration buttons.
It intentionally has no API calls, tracking, external scripts, customer data, forms or payment actions. Its robots meta is noindex,nofollow,noarchive.
For a hosted preview, deploy only this preview directory to an isolated preview host, add X-Robots-Tag: noindex, nofollow and do not attach production domains or application bindings. A complete production website preview remains pending source reconciliation.

## Implementation queue after source reconciliation
1. Preserve current routes, canonical URLs, genuine project assets and private-page controls.
2. Apply city punctuation and image-description corrections without changing layout.
3. Verify business profile URLs and approved contact details.
4. Review draft FAQ content in the progress document against the team's actual process.
5. Configure drywall Analytics only after the correct property is confirmed; no personal data in events and no click counted as a completed inquiry.
6. Prototype inquiry form and privacy notice on the duplicate. No real delivery until the destination and actual data handling are confirmed.
7. Optimize images and caching without changing composition; review all visible changes on the duplicate.
8. Point 2: prototype a useful estimator information page while retaining private application indexing protections. Decide production sitemap treatment after approval.

## External work already completed
- www DNS and 301 redirect published and tested.
- Google accepted About and Dana Point indexing requests; indexing itself remains pending.
- Homepage Rich Results Test detected valid Local business and Organization items; optional address and priceRange warnings do not justify inventing business details.
- Search Console reports 0 external links and 477 internal links.
- An older WriteUpCafe article points to the former drywall subdomain and old phone number. Correction requires owner access; no outreach has been sent.
- Mobile Lighthouse: Accessibility 97, Best Practices 96, basic SEO 100; performance score incomplete with NO_LCP. No real-phone test established.

Progress and draft copy:
https://docs.google.com/document/d/1lOVVaWtljj9_lolV_f3t1twfkunnhzyGeGXjIrxjYoc/edit

## Validation
- Prototype has an English language declaration, viewport, noindex protection, title and description.
- No production source/configuration files were changed.
- Confirm the preview HTML parses and its buttons only display local status messages before hosting.
