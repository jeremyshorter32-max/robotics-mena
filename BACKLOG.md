# Development backlog

Open items for roboticsmena.com. Tick items off (`[x]`) as they are done and add new ones as they come up.
**Before the password protection is turned off, go through every open item below.**

## Must do before going public

- [x] **Google Sheet connected** (10 Nov 2026): web app deployed, `sheet_url` set, test entries sent.<!-- Connect the Google Sheet for form entries. Deploy `integrations/google-sheets/Code.gs` as a web app
  from script.google.com (steps in `integrations/google-sheets/README.md`; it already points at the Sheet
  `1Af2GzhWl5YkrGS-XZ46HMJ3MlFqK2V1kAqFL9stzqXI`), put the `/exec` URL in `data/site.json` as `sheet_url`,
  publish, and send one test entry. Until then, forms only arrive by email. -->
- [ ] **Newsletter on Kit (in progress, 11 Nov 2026).** Until it is ready, the site runs a **waitlist** (13 Nov 2026): every sign-up form says
  "Join the waitlist" and entries go to the inbox and the Google Sheet "Sign-ups" tab; import them into Kit as the first
  subscribers (`syncAllSignupsToKit`), then switch the copy back to "Subscribe" in `src/logic.js` (nl*, subscribe, gate*, privBody). Decided: Kit free plan, English only, Monday 07:00 Gulf,
  owner approves each issue in a Claude conversation. Built: `scripts/newsletter.mjs` (email from site data, Kit
  draft/schedule), `.claude/skills/weekly-brief/SKILL.md` (Sunday routine), Kit sign-up sync in
  `integrations/google-sheets/Code.gs`. Still to do: owner creates the Kit account (sender address, domain
  records, double opt-in form, API key), key saved to the environment, Apps Script properties + redeploy,
  import existing sign-ups, first test draft, then the Sunday scheduled task. Update the privacy page to name
  Kit as the newsletter processor.
- [x] **Privacy page.** Published at /privacy (10 Nov 2026), linked from every footer and next to each form.<!-- The forms collect emails and names; link a plain-language privacy notice
  (what is collected, why, FormSubmit + Google Sheets as processors, how to be removed) from the footer and
  next to each form. -->
- [x] **Privacy page retention periods** set from GDPR/UK ICO, CNIL, CCPA and the UAE/Saudi/Qatar laws (11 Nov 2026).
  No legal entity is named, by the owner's decision.
- [x] **Footer "Open data & API" claim.** Removed (10 Nov 2026), also from the Work page.<!-- It promises open data (CC BY 4.0) and a read-only JSON API, but no API
  is published. Either publish the data files (e.g. `/api/companies.json` …) or reword the footer. -->
- [x] **Footer "About the team" link** removed (10 Nov 2026).<!-- goes to the home page. Add an About page or remove the link. -->
- [x] **Brief week label** now worked out from the newest brief item (10 Nov 2026).<!-- Brief week label is hard-coded (`s1week: 'Week 45 · 2 – 8 Nov 2026'` in `src/logic.js`). Make it come
  from `data/brief.json` or the build date so it can't go stale. -->
- [x] **Editorial policy and corrections (audit, 10 Nov).** Published at /editorial with a corrections log (`data/corrections.json`).<!-- Footer "Read the policy" goes to `/submit`, and the
  footer promises corrections are logged. Publish a short editorial and corrections page (or change the copy). -->
- [x] **Image rights (audit).** Done 13 Nov 2026: the five highest-risk newspaper photos (six placements: Lootah
  brief tile, Spotlight cover and home tile, Gecko chapter image, ADNOC humanoid, Saudi policy feature) were replaced with
  company images (YS Lootah, Gecko, Taurob, GMT Robotics) and the report PDFs rebuilt. Every image credit on the site now
  has a "Request removal" link (email to contact@roboticsmena.com, image and page prefilled). The remaining agency and
  newspaper photos stay credited, covered by that link and the editorial page's removal line.
- [x] **Bugs found in the audit** fixed (10 Nov 2026): raw target dates, Alat/Mowasalat match (now whole-word,
  also for logos and photos), notices for unknown `?c=` / `?s=` links, events separators, cross-month ranges, TBC
  months instead of invented dates, empty event filters hidden, Kenyo link replaced with Gulf News.
- [x] **Newsletter sample and stale copy** (11 Nov 2026): sample issue date, counts, tracker date and "new" flags
  now come from the data (flags expire 14 days after a record is added); time-bound brief takeaways reworded.
- [x] **Country card sources** (11 Nov 2026): cards link to the dossier's source list; countries without a dossier
  explain that counts come from the linked records.
- [x] **Arabic polish** (11 Nov 2026): number agreement everywhere a count meets a noun, "(press release)" and stat
  values translated, "110 ملايين درهم", one spelling per company name. A native-speaker read before launch is still advised.
- [x] **Score/dossier consistency** (11 Nov 2026): any verified deployment now scores at least Partial; UAE drones
  Partial while the GCAA suspension stands; Doha robotaxi record says trial (logged in corrections).
- [x] **Launch plumbing (audit), site side** done 13 Nov 2026: `sitemap.xml` and a public `robots.txt` built by
  `scripts/assemble.cjs` / `build-site.sh`, branded bilingual `404.html` (`static/404.html`), canonical and per-page
  Open Graph tags from each page's title and description, every page has its own description. GoatCounter added
  (site code `roboticsmena`). (Button contrast fixed by the indigo rebrand, 10 Nov 2026.)
- [x] **Launch plumbing, owner side** (13 Nov 2026): "Enforce HTTPS" ticked; GoatCounter account created (`roboticsmena`).
- [x] **Search engines, site side** (13 Nov 2026): IndexNow key (`static/<key>.txt`, key in `data/site.json`) and
  `scripts/indexnow.mjs`, run by the Deploy site action after every deploy (first ping: HTTP 202 for 10 URLs);
  Organization/WebSite structured data with the database search on the home page.
- [x] **Google Search Console** (14 Nov 2026): URL-prefix property https://roboticsmena.com/ verified with an HTML tag
  (in `partials/head-brand.html`; keep it, removing it un-verifies the site) and `sitemap.xml` submitted.
- [x] **Bing Webmaster Tools** (14 Nov 2026): imported from Google Search Console; IndexNow notifies Bing on every deploy.
- [x] **Categorization monitor v1** (14 Nov 2026): read-only scheduled checker for Fortinet, Symantec and McAfee
  (`scripts/catmon/`, `.github/workflows/categorization-monitor.yml`, README "Categorization monitor"). Live check: all
  three currently report "needs manual check" (Fortinet robots.txt disallows the lookup; Symantec needs its own POST after
  a human check; McAfee returns 403), so it alerts once per vendor to check by hand.
- [x] **Categorization monitor** (decided 14 Nov 2026): no Playwright dependency; blocked vendors stay "needs manual check".
- [ ] **Web-filter submissions:** pack and Claude-in-Chrome prompt in `docs/launch/web-filter-submissions.md`. Results of the
  16–17 Nov 2026 run (checked by hand):
  - Fortinet: already **Information Technology**; Symantec/Broadcom: already **Technology/Internet** (no submission needed).
  - McAfee/Trellix: was "Uncategorized URL"; **submitted** Technical Information (+ General News) on 16–17 Nov, no ticket number.
    **Still "Uncategorized URL (Unverified)" on 28 Nov**, past its 3–5 business days: resubmit (prompt in the 28 Nov chat).
  - Palo Alto: was Unknown / Newly-Registered-Domain (High-Risk). **Done, 28 Nov:** now **Computer-and-Internet-Info, Low-Risk**
    (request eb23696f-1341-4c00-9149-df4eff7550c7). The Newly-Registered-Domain tag remains; the domain was registered
    1 Nov 2026, and the tag normally lapses about 30 days after registration (around 1 Dec). Recheck in early December.
  - Symantec/Broadcom: still **Technology/Internet** (28 Nov). Fortinet: not rechecked 28 Nov (image captcha); was Information Technology.
  - Cisco Talos and Check Point: need a (free) Cisco / Check Point UserCenter login; not submitted yet.
  - Zscaler and Netskope: lookup tools are now customer-only; nothing to submit without an account (an office on those can ask
    its IT team).
  - Forcepoint: customer support portal only; skipped.
- [x] **Password turned off** (13 Nov 2026): the deploy builds with `PUBLIC_LAUNCH=true`; every other open item was deferred
  by the owner. `SITE_PASSWORD` secret deleted (16 Nov 2026). Owner to do: submit roboticsmena.com
  for web-filter categorisation (Science/Technology or News): Zscaler (sitereview.zscaler.com), Palo Alto, Fortinet,
  Cisco Talos, Symantec/Broadcom, Netskope, Forcepoint, McAfee/Trellix, Check Point.

- [x] **"From X this week" strip** (12 Nov 2026): hand-picked posts from official accounts in `data/xposts.json`,
  shown as plain cards; X's embed loads only on "Show post" (privacy page updated). Posts appear only once their
  status is "approved". The Sunday routine suggests new ones.

- [ ] **Admin portal (private)** (requested 14 Nov 2026). Approvals and ad-hoc pushes for the weekly data, running the
  research agents, traffic (GoatCounter) and sign-ups (Sheet/Kit) in one place. Plan: `docs/admin-portal/PLAN.md`.
  Decided 14 Nov: no admin page on the public site and no portal password; a Cloudflare Worker on a `workers.dev`
  address behind Cloudflare Access with Google sign-in (DNS stays at GoDaddy, so email on Microsoft 365 is untouched);
  $0 on free plans; roles owner / editor / viewer for future collaborators. Phase 1 built 14 Nov (`admin/`: approvals inbox with
  record-level preview, approve/send back/reject, agent runs, leads; 16 tests). Deployed 14 Nov to
  https://roboticsmena-admin.broken-heart-81fa.workers.dev behind Cloudflare Access (one-time PIN, owner
  contact@roboticsmena.com) with the GitHub App `robotics-mena-admin` connected (14 Nov). Requests, Backlog and Metrics tabs added
  14 Nov; research runs as Claude scheduled tasks (zero cost, no API key). GoatCounter and the Sheet's sign-up counts connected
  14 Nov (all Metrics panels live). Later: Google sign-in, rename the workers.dev subdomain; the weekly scanner must be switched on to fill the inbox.
- [x] **Admin portal: Schedule tab** (15 Nov 2026): the Claude scheduled tasks (`admin/scheduled-tasks.json`), next run, last result,
  missed runs, links to results and sessions, the last 10 runs, live refresh every minute. Runs log themselves with
  `node scripts/run-log.mjs <task> <status>` on the "Scheduled task log" issue (label `agent-runs`); each task's prompt must call it.


## Social (10K followers on each platform)

Plan: `social/STRATEGY.md`. Agents: `.claude/skills/social-{analyst,strategist,creator,community}`. Set up on 14 Nov 2026.
- [x] **Social system v1** (14 Nov 2026): strategy and milestones, voice, account set-up pack, cadence, the queue validator, posting pack and
  metrics (`scripts/social.mjs`), the card, PDF-carousel and Reel renderer (`scripts/social-cards.cjs`), profile banners and highlight covers
  (`brand/social/`), four agent skills, portal approval for `social/` branches, tests. First week (2026-w47, 22 posts) written and rendered.
- [x] **Accounts created** (14 Nov 2026) under @roboticsmena: LinkedIn, Instagram, X, Reddit (u/RoboticsMENA, r/RoboticsMENA);
  `social/accounts.json` marked live. All four links checked by the owner on the live site. Reddit links to the site are allowed
  from 12 Dec 2026. Reddit blocks automated reads from cloud sessions, so the owner gives the Reddit counts too.
- [ ] **Owner:** turn on two-factor authentication on all accounts; link Instagram to a Facebook Page (needed for Buffer).
- [x] **Launch campaign and Content Library** (14 Nov 2026): `social/campaigns/launch-2026.{json,md}` (profile-filling posts for 15 Nov,
  launch-week outreach kit, GITEX run-up, live templates and story frames, recap, checklist and shot list) and the Content Library page
  (https://claude.ai/artifact/VLvATizyqX8AuX4t3WtmM2, `scripts/social-library.mjs`) for viewing, copying and downloading every post.
- [x] **English-only social** (owner, 14 Nov 2026): all post, card and kit copy rewritten in English; the validator refuses Arabic
  while `social/cadence.json` languages is ["en"]. Owner to drop "EN/عربي" from the Instagram and X bios.
- [ ] **Later: Arabic social posts** (add "ar" to `social/cadence.json` languages; Strategy section 7).
- [ ] **Social pack v2 sign-off** (14 Nov 2026): photo-led redesign using the site's cleared press images (`social/images.json`),
  cards as JPEG, 4 more X posts with cards. Owner reviews at https://claude.ai/artifact/Ao2fSzm4HETqS8Toybg9EU; then Claude applies
  the requested changes and republishes the Content Library with the approved posts.
- [ ] **Owner: scheduler.** Connect LinkedIn, Instagram and X to Buffer (free plan) or use the native schedulers.
- [x] **Admin portal redeployed** (14 Nov 2026, version 85664a39): it now accepts `social/` pull requests; still behind Access, secrets kept.
- [x] **Scheduled tasks switched on** (14 Nov 2026): "weekly social run" Sun 15:37 Gulf (Analyst → Strategist → Creator, after the 13:43 brief)
  and "daily social engagement" Mon–Fri 07:13 Gulf.
- [x] **Site links** (14 Nov 2026): "Follow Robotics MENA" row in every page footer and the brief pop-up's thank-you step,
  `sameAs` in the Organization structured data, and the newsletter footer, all read from `social/accounts.json`.
- [ ] **Owner decisions:** paid boost ($5 to $10 a day on LinkedIn or Instagram) under consideration (14 Nov); X Premium and event filming
  not taken up for now.
- [ ] **Later: portal Social tab** (today's posts with copy buttons and images, a follower-count form) to replace the GitHub issue and PR body.
- [ ] **Later: auto-publishing via APIs** (LinkedIn Community Management API app review, the Instagram Graph API via a Meta app, the X API paid tier, the Reddit API),
  still with approval in the portal first.

## Content and research

- [x] **Arabic brand name** (13 Nov 2026): «روبوتات الشرق الأوسط وشمال أفريقيا» everywhere (short forms such as
  «سجلّنا» in running text); the build now rejects the old «روبوتكس مينا».
- [ ] **Dubai robotic villa report: queued** (pulled from the site 15 Nov 2026 so the ADNOC/Gecko report launches on social first;
  waiting in Approvals as branch `report/dubai-robot-villa`; approve it after the ADNOC social launch). Approved 15 Nov: reworked around DXB ConTech's April programme plan (five partners,
  460 m² villa in Al Barsha First, eight robotic trades, 62 weeks) with a positive framing on robotics adoption in construction;
  EN/AR PDFs rebuilt; becomes the home-page Spotlight when merged. Würth Professional Solutions added. The PDF script now takes section headings
  from each report (the old "ADNOC robotics timeline" heading no longer leaks into other reports).
- [x] **Week 46 extras** (decided 14 Nov 2026): kept (d59–d62 and the Saudi AV-rule source update stay live).
- [x] **Defence and weapons makers** (decided 14 Nov 2026): not included. The ten held-back records stay out, Marakeb Technologies
  was removed, and the weekly scan and request skills already exclude defence and weapons makers.
- [x] **Second research pass** (13 Nov 2026): +26 companies, +25 deployments (medical, agri, education, cleaning-robot
  operators and dealers, KAUST/KU spin-outs, Qatar/Oman/Jordan/Bahrain), every source opened and checked to load.
- [x] **Second-pass leads checked** (13 Nov 2026). Added companies: DARBCO (JO), ATLAB (AE), Jacky's Business Solutions (AE),
  Inc Robotics (SA), Albariq Equipment (AE), BK Fire/Icosium (DZ), Hollyway (SG → MA, EG), and the arm makers KUKA, ABB Robotics,
  Universal Robots, FANUC and Kawasaki Robotics. Added deployments d63–d66 (KUKA at Almarai Al Kharj, KUKA RoboCafé Dubai,
  Hollyway–XAR drone plant in Morocco, No Competition–Jiangsu Yunmu humanoid framework). Rejected: EduRobotKits (no trace),
  iFarm and AgriEdge (not robotics). AgiBot–Vodafone Qatar was already added as d59.
- [ ] **Leads still weak or blocked:** Ednex and Nupology (own site only), XAR Aerospace (one source), Al Yousuf Robotics (nothing since
  2018, site behind a bot check), Hygiene Tech (city and website unconfirmed; 2021 LeoMop deployment for an FM firm), ABB robots at
  Almarai (only on ABB pages that would not load), Comau (trade-show presence only), Yaskawa, Doosan, Techman, Stäubli and Epson
  (no usable MENA source).
- [x] **Libya and Iraq** (decided 14 Nov 2026): not added as covered countries; LYBOTICS and the Warith surgery stay out.
- [ ] **Miral HQ cleaning robot.** Researched 14 Nov 2026: Gausium (the owner's guess) is now a company record, but no public source
  names the maker, contractor or deployment at Miral HQ. Add a deployment only if the owner supplies a source (e.g. a branded photo or post).
- [x] **Bahrain drones** (14 Nov 2026): confirmed on the official government portal (bahrain.bh, page updated 30 Aug 2026):
  all drone operations and permit applications suspended since 28 Mar 2026. Added as a regulation in the Bahrain dossier and
  cited in the drones score (still Partial).
- [x] **Thin entries re-checked** (13 Nov 2026): Shamal, Avelabs (now part of Arrow), Marakeb, Firnas, ATLAN confirmed;
  Aerosmart, Airscope, Drone Film Arabia, RoboMecs, Lebotics, Clear Sky Drones, KAT, Robotics Corner labelled
  "Company-reported" on the site; Aerial Solutions removed (military drone JV, Defense News 2022).

- [x] **VORTEXINFO in Qatar** (checked 14 Nov 2026): no Qatar entity, office or registration. Parent 汉嘉数智 (SZ 300746, owns 51%)
  lists ~91 subsidiaries, all in mainland China, and no overseas assets (2025 annual report, 2026 half-year report). Its 2025
  report only claims "high-level recognition" in Qatar and Abu Dhabi, naming no client. Qatar MOCI trade names and the QSTP
  directory: nothing. Record stays UAE-only.
- [ ] **VORTEXINFO, two registries to check by hand** (they block automated access): the QFC public register
  (https://eservices.qfc.qa/QFCPublicRegister/PublicRegister.aspx) and Qatar's Single Window CR inquiry (https://sw.gov.qa);
  search "Vortex", "Vortexinfo", "Hanjia", "Fortai", "فورتكس". Optional; only changes the record if something turns up.
- [x] **Link deployments to policy programmes** (13 Nov 2026): `scripts/link-programmes.mjs` suggests and applies links;
  wired into the scanner PR, the research-report and weekly-brief skills. The 16 unlinked deployments were reviewed:
  none is clearly driven by a profiled programme, so none was linked.
- [x] **Supplier map coordinates** (13 Nov 2026): Mountain View added; the build warns when an international
  supplier's HQ city has no coordinates.
- [ ] **Lead: EgyRobo (Egypt), from the owner, 5 Dec 2026.** Founder David Beshara says on LinkedIn that EgyRobo helped update Egypt's
  industrial and import rules, including how robots are classified under HS codes; his photo shows a KUKA arm branded EgyRobo.
  Not in the database yet. Next weekly scan: find primary sources (company site, Egyptian government or press) for what EgyRobo
  builds or integrates and any named deployments; add the company and deployments only if they verify. No defence work.

## Features

- [ ] **Map UX refresh with a 3D element** (requested 29 Nov 2026). Today the map is a flat d3-geo SVG (`mena-map.js`, `vendor/d3`,
  `vendor/countries-*.json`) with type pins, time-lapse, supplier arcs, tour, clusters and the readiness layer. Plan:
  - **Tool:** MapLibre GL JS (open source, free, no API key) for a pitched 3D view and globe projection, plus deck.gl layers
    for 3D columns (deployments per site or per country, extruded by count) and great-circle supplier arcs that rise off
    the map. Base map from our own country shapes (no tile service) or OpenFreeMap tiles (free, no key). Zero running cost.
  - **Keep:** every current feature (type pins and hover cards, time-lapse, arcs, tour, clusters, readiness layer, phone
    bottom sheet, Arabic RTL), the country rules in CLAUDE.md (no Israeli flag or companies; no Libya or Iraq entries), and a
    flat 2D fallback for reduced motion, low-end phones and browsers without WebGL.
  - **Check:** speed on phones (lazy-load the 3D libraries only on /map and the home hero), the smoke test, and a side-by-side
    review with the owner before it replaces the current map.
- [x] **Resources page: archive of past briefs and Spotlight reports, behind a sign-up wall** (requested 15 Nov 2026; built 15 Nov:
  `/resources`, `pages/resources.html`, `rsVals` in `src/logic.js`; in the nav, footer, brief pop-up and sitemap; privacy page updated).
  A new `/resources` page listing every past weekly brief (by week, with its five signals) and every Spotlight report
  (interactive page + EN/AR PDFs), newest first, filterable by country and topic. Viewing anything needs an email sign-up
  that **commits the reader to receive future briefs** (clear consent wording next to the button, linked privacy page).
  Notes for the build:
  - [x] **Archive the briefs** (done 15 Nov 2026): each week's brief is kept in `data/briefs/<YYYY>-w<NN>.json`
    (`scripts/archive-brief.mjs`; the weekly-brief skill adds it to the brief's own pull request, so approving the brief archives it).
    Back-filled: week 45 (2 – 8 Nov) from git and week 46 (9 – 15 Nov, the current brief). The withdrawn 13 Nov week-46 draft is
    superseded by the published week 46 and stays only in git. Validated on every build (same rules as the live brief).
    Spotlight reports are already kept in `data/stories.json` with PDFs in `media/reports/`. Old git branches are kept.
  - **Same wall as the reports:** reuse the existing Spotlight gate (sign-up → FormSubmit + Google Sheet → Kit once
    connected), so one sign-up unlocks everything and returning readers stay unlocked.
  - **Honest about protection:** the site is static, so the current gate is a soft wall (the content is in the page code).
    That suits lead capture. If the archive must be truly private, serve it from the Cloudflare Worker with a signed
    link sent by email (double opt-in), which also proves the address.
  - **Consent:** the sign-up becomes a newsletter subscription; update the privacy page and the Kit form (double opt-in)
    accordingly; record consent text and date in the Sheet.
  - Add to nav and footer, the sitemap (the listing page only), the brief pop-up ("Browse past briefs"), and the portal Metrics
    (archive sign-ups).
  - Built as specified, with these choices: briefs and reports are listed (titles, week labels) before sign-up, and the signals and PDFs
    open after it. The gate is the site-wide one, so earlier sign-ups are already unlocked. Topic filters are tagged from each item's
    own words (Healthcare, Mobility, Delivery & logistics, Humanoids & embodied AI, Drones, Industry & energy, Service robots); a `topic`
    field on brief items would make that exact. Consent wording (English, plus the Arabic shown) and its time go to the Sheet as
    `consent` and `consent_at` columns, and to the FormSubmit email.
- [x] **Resources archive sign-ups in the portal Metrics** (16 Nov 2026): the Sheet's stats now count sign-ups by source and the
  archive's own total, unique and weekly figures; Metrics shows them. Sheet script updated and redeployed by the owner (16 Nov). Also fixed the weekly sign-ups chart, which never appeared.
- [ ] **Resources page, still to do:** Kit double
  opt-in once Kit is connected; the signed-link (truly private) option if the archive ever needs to be private.

- [ ] **GitHub Pro: make the repository private** (owner decision, 15 Nov 2026). Today the repository is public, so the social
  strategy, plans, backlog, portal code and agent instructions are readable by anyone (the live site is public anyway). GitHub Pages
  on a private repository needs GitHub Pro (about $4 a month, billed to the jeremyshorter32-max account).
  - **Owner:** upgrade at https://github.com/settings/billing (Pro), then repository Settings → General → Danger Zone →
    Change visibility → Private. Check Settings → Pages still shows the site as published from Actions afterwards.
  - **Actions minutes:** private repositories get 3,000 a month on Pro (public ones are unlimited). Current use is well inside
    that: each deploy takes about 1 minute (about 15 to 25 a day on busy build days, fewer once things settle) and the
    categorization monitor about 20 seconds twice a day. Expect a few hundred minutes a month.
  - **Check after switching:** the site still deploys on the next push; the admin portal (GitHub App) still lists pull requests
    and the Schedule tab still reads the run log; the Claude scheduled tasks still push (they use the attached repository, not
    public access); anything that read public URLs on raw.githubusercontent.com or api.github.com without a token (none known
    in the site) would stop working.
  - The live site, its pages and media stay public; only the source becomes private.

## Nice to have

- [x] **Smoke test before deploy** (17 Nov 2026): after a one-character slip in `src/logic.js` blanked every page for about
  13 minutes, `scripts/smoke-test.mjs` opens every built page in headless Chrome (no new dependencies) and the deploy stops if
  any page throws a script error, logs a console error, or renders without its heading. Checked: it fails on that bug.
- [x] Image placeholders such as `{{ x.flag }}` were requested before the page filled them in (harmless 404s). Fixed 18 Nov 2026:
  the build writes them as `data-tpl-src` and `support.js` restores `src` when it reads the template; no failed requests left.

- [x] **"From X" kept current** (17 Nov 2026): the home strip is now "Latest from X" and shows only posts from the last
  14 days (older ones drop off by themselves and stay on company and country pages); the validator checks each post's date
  against its id and rejects posts added more than 14 days after posting; the weekly-brief skill has the rules (recent,
  about robotics, official accounts, how to find them). The three posts from Jul 2025 to Feb 2026 no longer show on the home page.


- [ ] Hide the inbox address in form URLs by switching FormSubmit to its random alias (offered in the
  FormSubmit dashboard after activation), so scrapers can't harvest contact@roboticsmena.com from the code.
- [x] Home-page map runs an ambient looping tour while in view; stops at first interaction; off with reduced motion (13 Nov 2026).
- [x] Map page on phones: swipe-up bottom sheet (peek / half / full) for the deployment list; full mobile check of
  every page on 3 phone sizes, EN and AR (13 Nov 2026): fixed 320px-wide overflow and 9–10px badge text.

## Done recently (for reference)

- [x] contact@roboticsmena.com site-wide; FormSubmit activated and tested (Work with us test arrived).
- [x] Get the brief pop-up, privacy promise on every sign-up, Work with us page and form.
- [x] Map: time-lapse, type pins, readiness layer, supplier arcs, tour, fan-out, performance, MENA-only start view.
