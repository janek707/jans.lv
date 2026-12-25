# jans.lv backlog

Build a compact public catalog of engineering projects with concise English copy, a consistent Lab design, and a minimal static HTML, CSS, and JavaScript architecture.

Work proceeds one step at a time after separate owner approval. A backlog item grants no authorization to implement or deploy it. Deployment requires separate owner approval.

## Stage 1 — Site structure

- [ ] Keep Project Hub at `/` and show the full project catalog on the home page.
- [ ] Redirect `/projects/` to `/` so existing catalog links still work.
- [ ] Keep all five article URLs: `/projects/433mhz-relay-troubleshooting/`, `/projects/5inch-freestyle/`, `/projects/kraslavas-kauss-2025/`, `/projects/lab/`, and `/projects/wifi-bridge-biquad/`.
- [ ] Remove `projects/_template/`, `projects/7inch-los/`, and `projects/fpv-wing/` from the site.
- [ ] Keep the existing 404 page with a working link back to Project Hub.
- [ ] Add an About page and update site navigation and internal links to point to the retained and new pages.

## Stage 2 — Design

Depends on the page structure from Stage 1.

- [ ] Apply the Lab palette across the site. Use `#0D1117` for the background, `#161D26` for surfaces, `#2B3542` for borders, and `#2DD4BF` for accents.
- [ ] Unify typography, header, footer, navigation, and project cards across the site.
- [ ] Use one visual template for all five articles, with consistent placement for text and media.
- [ ] Apply the shared design to Project Hub, all articles, About, and 404. Ensure layouts work on mobile and desktop.

## Stage 3 — Code simplification

Depends on the page structure and shared design from Stages 1 and 2.

- [ ] Remove duplicate CSS by using shared custom properties and component styles.
- [ ] Remove duplicate catalog JavaScript and keep `data/projects.json` as the sole catalog data source.
- [ ] Reuse the existing gallery and lightbox logic for article images.
- [ ] Keep the site on static HTML, CSS, and JavaScript with no frameworks, CMS, databases, or additional dependencies.

## Stage 4 — Content revision

Keep the site in English and preserve technically significant facts, photos, and videos. Word counts are approximate targets. Use facts confirmed in Stage 5 for the final copy.

- [ ] **433 MHz RF Relay** — Shorten to about 120 words covering the symptom, root cause, hardware fix, and result.
- [ ] **5″ Freestyle** — Shorten to about 100 words covering the build purpose, confirmed specifications, and key printed parts.
- [ ] **Krāslavas Kauss 2025** — Shorten to about 80 words covering the multi-camera drift shoot and the published video.
- [ ] **Lab** — Rewrite from scratch in about 150 words using the current, owner-confirmed state of the workshop ERP.
- [ ] **Wi-Fi Bridge Biquad** — Shorten to about 120 words covering construction, test conditions, and measured link improvement.
- [ ] **About** — Write a short English introduction using only details confirmed by the owner.

## Stage 5 — Accuracy and privacy

Confirm facts and review private details before finalizing Stage 4. Update metadata once the page structure and copy are settled.

- [ ] Verify the 5″ Freestyle camera, GPS, and beeper specifications, the Lab roadmap, and the Wi-Fi bridge status and plans. Update or omit unconfirmed details and review hard-coded footer years.
- [ ] Remove unnecessary details about private infrastructure, including Lab access and deployment details.
- [ ] Replace the Lab screenshots with captures of the current interface using demo data.
- [ ] Update page titles, descriptions, sharing metadata, and the sitemap to match the final routes and copy. Align the Krāslavas Kauss catalog description with the drift video article.

## Stage 6 — Final verification

Depends on completion of Stages 1–5.

- [ ] Verify preserved article URLs, the `/projects/` redirect, the About and 404 pages, navigation, images, galleries, and embedded videos.
- [ ] Check mobile and desktop layouts and confirm visual consistency across all pages.
- [ ] Confirm that normal catalog and gallery use produces no JavaScript errors.
- [ ] Prepare the verified site for deployment and obtain separate owner approval before deploying.
