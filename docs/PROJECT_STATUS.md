## 2026-12-06 — Current release checkpoint and sourced itinerary pages work

- Last verified GitHub main `4e55e5b783846add0e85e389787d6c9e799576da` from merged PR #17; exact Pages release passed run 47666432802, but existing VPS2 Coolify main 47666432738 **failed mandatory LIVE** apex/www SHA checks (old release still served) after container checks passed. Generated host HTTP 418 persists. No current-main native deployment receipt observed; do not declare the new routes LIVE on custom domains yet.
- Source-backed editorial multi-stop content is public on Pages. One competitor reviewed: Travelnet Cuba (hotel/tour/excursion/car and multi-stop discovery); CUBARESORT's bookable supplier engine remains blocked by operator/provider authorization.
- New branch work prepares nine crawlable multilingual pages for the existing three routes with original UNESCO/Cuba Travel context, canonical and hreflang links, full-manifest integrity, accessible source links and responsive/print CSS; not yet merged or certified LIVE on apex/www.
- No changes to payments, booking, personal-data intake, DNS/mail, or VPS infrastructure. Keep incomplete supplier, legal, scope, image-rights and mail delivery tasks owner-dependent and pending explicit approval.

# Current status — 2026-11-07

Signed: Codex — ChatGPT Work. Production baseline `060b7882f25a3525e7f57a8ca750031e2be1c831` is verified on generated host, apex and www with the complete manifest; Pages and native-container checks passed. The premium FR/EN/ES guide and local lodging notebook are live. This does not activate real reservations, supplier APIs, payments or dispatch.

Documentation PR #9/#12 are being reconciled after the recovery. Their next main release requires a fresh exact-SHA receipt in [issue #10](https://github.com/takatakca/CUBARESORT.CA/issues/10). Future automatic webhook delivery remains unverified; the recovery used the separate VPS2 controller. See [dated recovery evidence](AGENT_HANDOFF.md). All earlier status snapshots below are historical.

---

# Current implementation update — 2026-11-04

Signed Codex. Current publication branch main is SHA 7e6a63cee07d20932c33db3fb5b2d33fae4108a2. PR #11 was merged as 1dfef4e6c05eba1f1c38286f094cb29d96856e55; the later main commit versions all generated first-party stylesheet/module URLs with the full release SHA to prevent mixed browser-cache releases.

- Current-main Node 22 validation/build and Pages run 41808241223 passed; Pages serves the exact full SHA and expanded manifest.
- Coolify run 41808241176 passed the production-container job but failed external live verification: the generated Contabo hostname did not serve the expected SHA. Apex/www production currency is therefore **not verified** for current main.
- Premium content on main includes four resort profiles / 12 locale pages, three guides, a 21-entry sourced marketplace pilot and a browser-local travel notebook. The server-only reservation/fulfilment code is a prototype, not a production API.
- No supplier inventory, live prices, booking, payment, customer lead intake, AI operation, driver dispatch or CUBARESORT-specific TAKATAK V1 identity scope is active. Issue #2 remains open. Mail delivery remains untested.
- No DNS, mail, Coolify configuration or credentials were changed.

Next: restore an authorized deployment path for the existing Coolify resource, deploy the unchanged main SHA, and verify the generated hostname, apex and www against the full SHA and every release-manifest digest. Preserve Pages as fallback. Human mobile/screen-reader, image-rights and source reconfirmation remain outstanding.

# Project status — CUBARESORT.CA

Historical status snapshot — 2026-10-26. Superseded by the current-main checkpoint at the top of this file. Repository `takatakca/CUBARESORT.CA`; publication branch `main`.

## Last verified production release before the 2026-11-04 current-main checkpoint — 2026-10-21 (historical)

- Main `c8c328aa2b48f1e72a219af7f34df930966aaf8a` passed 43 tests/build, Coolify/container/live run [39526121459](https://github.com/takatakca/CUBARESORT.CA/actions/runs/39526121459) and Pages run [39526121488](https://github.com/takatakca/CUBARESORT.CA/actions/runs/39526121488).
- Generated Contabo, apex, www and Pages served that exact full SHA with all nine first-party SHA-256 digests; public web/MX separation passed.
- This proof includes the hotel-region filter group name, mobile-inquiry return-focus correction and all earlier main accessibility fixes. Real-device/screen-reader and photo-license acceptance remain open. Issue #2 still blocks commercial supplier, booking, payment and lead flows. Functional mailbox delivery remains untested.

## Empty-results reset focus — verified 2026-10-19

- Clearing an empty stays or hotel result previously hid the focused reset button with its empty-state container, leaving keyboard focus on hidden content.
- Each empty-state reset now returns focus to its corresponding visible search field. The regular reset controls are unchanged, and regression coverage protects both paths.
- Main `be0895e127692eea7baea8bcba7c44b39505372e` passed Coolify/container/custom-domain run 39324278262 and Pages run 39324278131, including exact SHA and all nine digests on every public host.

## Keyboard skip-link focus destination — verified 2026-10-19

- Make `#main` programmatically focusable so the existing visible skip link transfers keyboard focus into content rather than only scrolling in browsers with non-focusable-fragment behavior.
- The target remains outside normal sequential Tab order. Regression coverage protects the link and target relationship.
- Main `fc8777545a60b231c2334dc5557163f435ab1d2b` passed Pages run 39083227914 and the successful retry of Coolify/container/custom-domain run 39083227917, including exact SHA and all nine digests on every production host.

## Browser delivery security policy — verified 2026-10-17

- Add a strict self-hosted-script/style CSP to both the production response and static Pages markup; the only allowed remote images remain the existing Unsplash sources. Inline script/style execution is not allowed.
- Production additionally denies framing and disables camera, geolocation, microphone and payment browser features. The container verifier now asserts these response headers against the running image.
- Main `31cb2c6ab3b5ad911039b3327da889c23fa28378` passed Coolify/container/custom-domain run 39074598019 and Pages run 39074597959, including runtime header assertions, exact SHA and all nine digests on every public host.

## Honest no-contact fallback copy — verified 2026-10-17

- Correct the initial/no-JavaScript French directory copy so it no longer claims completeness or an offer relationship. Keep the partial, source-limited directory description visible before modules load.
- FR/EN/ES request benefit and clipboard-success messages now describe an unsent draft to copy and keep, without advertising the hidden email action while no official monitored recipient is configured.
- Main `46ddfe587802efbb8574345a650dc173b6d25415` passed Coolify/container/custom-domain run 39068210647 and Pages run 39068210584, including exact SHA and all nine digests on every public host.

## Mobile navigation focus continuity — verified 2026-10-16

- Mobile same-page links now move keyboard focus to the destination heading after the menu closes, instead of leaving focus on a hidden link.
- A responsive change to desktop width moves focus from the hidden mobile menu to the equivalent visible desktop navigation link, or to the visible brand fallback. Regression checks cover both paths.
- Main `0c184652431b0fb798c42b63280eee74bf9bc0d0` passed Coolify/container/custom-domain run 38975920255 and Pages fallback 38975920298, including exact SHA and all nine digests on every public host.

## Hide unconfigured contact action — verified 2026-10-16

- The email CTA is now hidden until a verified contact mailbox is configured; the clipboard-only draft remains available. This prevents an unavailable mail action from appearing functional.
- Initial HTML state, runtime configuration and CSS enforce that behavior; regression coverage added. Main `9809fd22a034ead16db9714bf18be69a11d95e0b` passed Coolify/container/custom-domain run 38974291261 and Pages run 38974291249, including all-host exact SHA and nine-digest verification.

## Hotel-specific unsent inquiry visibility — 2026-10-16

- Display the selected property's verified directory name in the inquiry modal, localized in FR/EN/ES and correctly cleared when the region changes; a native live status announces the context. No new contact/supplier or personal-data collection.
- A current-main production release with exact SHA and all nine file digests is required before this change is called live.

## Trilingual Cuba travel guide + future partners — 2026-10-16 (review branch)

- New separate branch `feat/cuba-editorial-guide-partners-20261016` adds professional editorial travel-guide art direction and three crawlable language pages with independently linked UNESCO, Cuban eVisa and Canada travel-advisory sources. Six editorial experience ideas explicitly distinguish free public walks, outdoor activities and excursions requiring later authorized local operators. No actual bookings, customer intake or rate advertising.
- Distinct localized titles/descriptions, canonical/hreflang, sitemap, WebPage structured data, responsive cards, accessible filter buttons and detail/partner-information dialogs, with main-page navigation. 14 SHA-256 protected first-party release files (existing 9 plus 5 guide files) when published. All production changes require fresh verified CI and exact SHA on Contabo/apex/www/Pages.
- Partner integration, real TAKATAK SSO, listing management, approved price revisions, AI backend and any 5% campaign are **planned only** in `docs/PARTNER_PORTAL_TAKATAK_V1_20261016.md`, blocked by issue #2 and required identity/operator/legal contracts. Existing verified main left unchanged; PR #7 remains separate.

## Card action accessible names — 2026-10-16

- Favourite and request buttons in repeated experience/property cards now include the current item name in their programmatic label, so screen-reader button lists distinguish each action.
- All templates and rendered call sites are covered for FR/EN/ES. Visible labels and draft-only behavior are unchanged.
- Starting verified production baseline is `87bfd6304017b63d5e8366da7cecedff97c9ccf0` (Coolify/container/custom-domain run 38961583924; Pages fallback 38961583852). This newer patch requires its own full container and all-host exact-SHA/nine-digest evidence.

## Resort research and microsite pilot — 2026-10-16 (review branch)

- Owner authorized detailed source-attributed resort profiles. The independent branch `feat/resort-microsite-research-20261016` implements FR/EN/ES shareable `?hotel=<id>` views for the existing 169 hotel names; two resorts have initial citations. Unknown amenities, seasonal operations and beach dimensions are explicitly shown as unknown, and no third-party images/reviews are republished.
- Existing verified production `main` is unaffected; this is an unmerged proposal pending CI and accessibility review. Static SEO-friendly paths and sourcing the remaining 167 properties are subsequent work, not yet complete. Production release proof must cover all original nine plus the new tenth resort-data checksum.

## Visible search keyboard focus — 2026-10-16

- Restored a high-contrast 3px focus outline on the stay search field's container, whose input CSS previously overrode the general keyboard focus ring.
- Regression check added. The latest confirmed full production release prior to this patch is `8c511044cb0232632940e38c42dc2e57cc2c02cd` (Contabo/apex/www run 38953151340, Pages run 38953151339). This newer change is pending its own tests and exact-main HTTPS release evidence.

## Mobile navigation accessible action — 2026-10-16

- The mobile-menu button now announces the correct localized action for its current state: open while collapsed and close while expanded, in FR/EN/ES and after a language change.
- Starting verified production baseline is `25ba3ce46118a97aaa8262e3cd14cd08dc49f2c1`; the newer patch requires its own container and all-host exact-SHA/nine-digest evidence.

## Reduced-motion navigation correction — 2026-10-16

- Found a destination-card scroll path that always requested animation even when reduced motion was preferred. It now shares the preference-aware scroll helper used by stay search. Source regression tests guard both entry points.
- The latest tested production release before this code change is `31e5911f6dce61b145b00d6226a6b11a753cc0be`; this patch must pass its own main/Contabo/apex/www exact-SHA/nine-digest release checks before it is called live.

## Verified automatic production release — 2026-10-16

Main `d64603349ed7c967590c41b7e2005cab391142de` automatically deployed through native Coolify Webhook `5yufbgsdz9bccmoe9h15vnzc` on 2026-10-16. Production container/live [run 38921978874](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38921978874) and Pages [run 38921978877](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38921978877) both passed. The live job explicitly reports `PRODUCTION_READY: true`, public DNS/mail separation, and full SHA plus all nine file digests on both apex and www.

The hosting incident is resolved. Later evidence-only main commits require their own normal automatic verification; the final current SHA/run/deployment is recorded in issue #1. Functional mail delivery is still untested. Earlier instructions to merge PR #6 or finish its acceptance describe the completed checkpoint.

## Current production hosting — 2026-10-16

- https://cubaresort.ca/ and https://www.cubaresort.ca/ now serve the separate Coolify application on Contabo `31.220.96.134`. Saved routing was applied successfully at 15:06 UTC, fixing the proxy 404 and issuing valid HTTPS.
- Initial domain acceptance passed exact main `ff907675207f32f0d113f07f01a1d7d11c97ed0e`, all nine asset digests, health and HTTP redirects on both hostnames.
- Existing native GitHub App main-push auto deployment remains enabled. `CUBARESORT_COOLIFY_PRODUCTION_READY=true` makes public DNS/mail separation and apex/www HTTPS checks mandatory for new main releases. Verify the new operations merge's actual webhook and CI before claiming its SHA current.
- Mail routes independently to MochaHost `209.42.24.127`; the original zone and confirmed bolonca document root are backed up. End-to-end mail delivery is untested. Pages remains an active fallback.
- Historical pre-cutover blockers below are superseded by `docs/DOMAIN_CUTOVER_20261016.md`; do not ask for missing-zone access or the old support request again.

## Product currently implemented
- Responsive editorial travel-inspiration site in static HTML, CSS and ES modules, with FR/EN/ES copy.
- Six editorial destinations and nine stay inspirations; filter/search/sort, shareable URL state and browser-local favourites.
- Directory of 169 named Cuban properties in 13 regions; names, arrival airports and provenance flags only. No real inventory, pricing or booking.
- Unsent trip-request draft with optional hotel-of-interest, copy-to-clipboard and disabled pre-addressed mail until official recipient verification.
- Baseline privacy/terms notices; no user account, payment or backend collection.
- Node 22 source checks and tests; static build; `release.json` for verifiable deployment.

## Travel draft date validation — 2026-10-16

- The frontend draft formatter now rejects past departure months rather than relying only on an HTML input minimum, and the dialog clears a previously selected past month when reopened.
- Added deterministic FR/EN/ES regression tests; the change does not collect, transmit or persist personal data. Publication remains pending the new main release's container and HTTPS SHA-256 checks.

## Verified accessibility release — 2026-10-15

- Multilingual accessible-name commit `050fd18cdac1ea1a84299be1317bc4155b796bb3` passed 31 tests, build and Pages run 38826028471. Its first Coolify verifier expired during a deployment queue delay; follow-up main `894e5eae6fe0aad0bfdd4411bcd328d07511373b` passed container/live run 38827678357, exact SHA, all nine digests and health. Live FR/EN/ES label inspection passed.

- Functional commit `b607f3bfaa0c81585237547f8c3c690e87fce11e`: [Contabo container and live workflow 38790752444](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38790752444) passed exact SHA + nine file digests; [Pages workflow 38790752455](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38790752455) passed.
- A subsequent documentation-only commit requires its own fresh release verification; check current main. Custom-domain cutover remains blocked.

## Dialog keyboard acceptance follow-up — 2026-10-15

- Live keyboard traversal found that forward Tab could leave the open inquiry dialog after its final action and briefly focus the page body. Both modal dialogs also lacked explicit `aria-labelledby` relationships.
- Commit `e6dd1d26a36e72ca580bcfb79a8bae1b24eaa0f5` adds forward/reverse focus containment, explicit visible heading names and regression coverage. Contabo run 38818276620 and Pages run 38818276543 passed; independent exact-SHA, all-nine-digest and health verification passed after the rolling replacement stabilized.

## Accessibility improvement — 2026-10-15

- Fixed keyboard focus loss after interactive region-chip and favourite-card re-render; added static regression guards. Requires latest main live release verification before marking deployed.

## Custom-domain Passenger error and preflight — 2026-10-15

- Screenshot confirms a Passenger error on the old MochaHost site; external HTTPS returns 500. Without the legacy site account/logs, the underlying application exception cannot be determined.
- Added a read-only DNS guard and unit tests to reject an unsafe apex+MX web cutover when the custom-domain production-ready check is enabled. Await new main's container/HTTPS pipeline before marking this safeguard deployed.

## Current Contabo status — 2026-10-15

- The owner selected Contabo/Coolify with automatic deployment. Separate resource `ci7ltew4v50e4fwq63tfvtg6` is running healthy on `31.220.96.134` using `Dockerfile.coolify`, port 8080 and the existing GitHub App's main-push webhook.
- Verified release `5f47930af670fa387f6f5990b42394d8c62a7d11`: actual production container tests and external HTTPS exact-SHA/nine-file-digest check passed in run 38776838876. Native Coolify webhook deployment xofxdyeudps7innbmlkqzwzv succeeded; browser rendering was verified.
- Working HTTPS URL: https://ci7ltew4v50e4fwq63tfvtg6.31.220.96.134.sslip.io/ . GitHub Pages remains the fallback.
- Custom domain still points to MochaHost and returns Apache 500. Its existing DNS zone is not in the accessible accounts, and its apex MX requires preservation. The application/pipeline are installed; the custom-domain cutover remains blocked.
- This documentation update triggers a newer release; verify its current main SHA and live file digests before claiming that newer version is published.

## Historical deployment baseline
- Baseline `main`: `fb5f9d60e9ee251d59121d94f27c4231ac8c9d2a` (2026-10-15 13:47 UTC).
- Workflow run [38745782187](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38745782187): build, Pages deploy, public exact-SHA check all succeeded.
- Pages path: https://takatakca.github.io/CUBARESORT.CA/ . The existing check verifies `release.json` commit plus homepage and assets; current development strengthens it to check per-file digests.
- Custom domain `cubaresort.ca` last known to point to MochaHost `209.42.24.125` and return Apache 500. The current browser check also returned HTTP 500. **Do not claim the custom domain is launched.**
- Public Pages content could not be directly re-fetched from this session's web/network clients; the documented CI release verification is the available evidence for the baseline. Re-check via latest Actions on any new push.

## Verified release-integrity delivery
- Code commit: `3e9e10376f22532f0d24242a5598055e29bdf324`.
- Run [38773832573](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38773832573) passed tests, build, actual Pages publication and public file-by-file SHA-256 verification.
- This status document is updated in a follow-up commit; check the newest `main` SHA and run before announcing *that* release.

## Separate remaining blocks
- [Issue #1](https://github.com/takatakca/CUBARESORT.CA/issues/1): final automatic custom-domain release evidence; initial DNS, routing, TLS and full-SHA checks have passed. Functional mail delivery remains explicitly untested.
- [Issue #2](https://github.com/takatakca/CUBARESORT.CA/issues/2): supplier feeds, operator identity, legal terms, consent, payment/booking and TAKATAK tenant-scoped integrations; none are authorized or implemented.
- [PR #3](https://github.com/takatakca/CUBARESORT.CA/pull/3): separate Next.js conversion, not part of the current static Pages path and not approved for merge.

## Acceptance gate
A commercial booking solution is not complete until an authorized supplier/API, responsible operator, legal framework, secure payments and verified production flows exist. Successful Pages publication is **only** an informational-site release.

## Historical release evidence from PR #21 · December 2026

The entries below describe the releases checked on their respective dates. The December 11 result for `4e55e5b7` does not certify the December 20 main revision `a7b5a13ad83e25029411e2aa09cc4c4165f657d5`. Keep #21 in draft until the VPS2 deployment receipt and normal GitHub webhook delivery are verified for the same application. Track both in [issue #10](https://github.com/takatakca/CUBARESORT.CA/issues/10).

### 2026-12-11 follow-up — canonical apex/www LIVE confirmed

A fresh read-only Actions probe on 2026-12-11 fetched expected main directly from Git and verified both canonical production hostnames:

- Apex `https://cubaresort.ca/`: exact SHA `4e55e5b783846add0e85e389787d6c9e799576da` and SHA-256 integrity for every current release asset — PASS.
- WWW `https://www.cubaresort.ca/`: same exact SHA and full release-asset SHA-256 verification — PASS.
- Public DNS preflight — PASS; web A target `31.220.96.134`, mail remains on separate hostnames.
- Generated sslip.io diagnostic route still returns HTTP 418; it is not the canonical apex/www host and neither canonical result failed.
- Node22 static validation/build run [48802267575](https://github.com/takatakca/CUBARESORT.CA/actions/runs/48802267575) and production-container/read-only diagnostic workflow [48802268295](https://github.com/takatakca/CUBARESORT.CA/actions/runs/48802268295) completed success. The main-push-only exact-live job was skipped because the trigger was a PR, not a main push.

This is current public LIVE byte verification, not evidence of a new deployment. Issue #19 remains open solely for the missing native deployment receipt from the existing VPS2 Coolify resource and proof that the normal GitHub App main-push webhook deploys to that same resource. Do not push/merge main to test the webhook, create a duplicate app or alter DNS/MX.

The 2026-12-09 Pages proof remains the latest Pages evidence; the Dec11 workflow did not inspect Pages or `/healthz`. Functional mail delivery remains untested.

Google Drive was not updated: its connector is disabled by admin and installation is unavailable in the current environment.

---

### 2026-12-11 — Current continuation status

Current `main` was fetched directly and remains `4e55e5b783846add0e85e389787d6c9e799576da` (latest main commit dated 2026-12-06 15:21:35 UTC). No main push, merge, production action or DNS/MX change occurred in this session.

The latest usable exact-LIVE evidence remains issue #19's owner-recorded 2026-12-09 09:39 EST audit: apex, www and Pages all reported the same full SHA; 34/34 release-manifest entries matched; 5/5 sampled first-party files matched their SHA-256 values; `/healthz` returned HTTP 200 `ok` on apex and www. Direct raw endpoint reads on 2026-12-11 were inaccessible through the available web tool, so this session does not claim fresh production verification.

PR #21 remains an open draft, documentation only. Its Vercel status reported successful deployment of the PR preview (not production). Before this refresh its branch compared to main as 5 commits ahead / 0 behind, with exactly five documentation files changed. PRs #18 and #20 remain open/unmerged.

Issue #19 remains the operational P0: native deployment receipt from the existing VPS2 Coolify application and proof that normal GitHub App main-push delivery reaches the same resource are missing. Obtain owner-authorized VPS2 access and those exact receipts; do not force a deployment by pushing main or create a duplicate application.

Current GitHub metadata reports `main.protected=false` and required-status-check enforcement off. This is a separate owner/admin governance decision; no branch rules were changed.

Google Drive connector lookup reports disabled by admin and installation unavailable; connected-browser context is also unavailable. No Drive notes were updated. No email was sent or edited.

[Latest dated handoff](AGENT_HANDOFF.md).

---

### 2026-12-10 — Rotation LIVE checkpoint

The public editorial site is reported current on main `4e55e5b783846add0e85e389787d6c9e799576da` by the independent read-only audit recorded in issue #19 on 2026-12-09 09:39 EST: apex, www and Pages all returned the same release SHA; the 34-entry manifest matched across hosts; five first-party file digests and `/healthz` passed on apex/www. A fresh raw endpoint read on 2026-12-10 was unavailable through this session's web tool and is not represented as a new probe.

Main Pages run 47666432802 passed. Main Coolify run 47666432738 passed the production-container job but its exact-live job failed on 2026-12-06 during the then-stale deployment; the subsequent 2026-12-09 owner-recorded check reports public reconciliation. Open PRs #18 and #20 remain unmerged. Issue #19 remains open for the native VPS2 Coolify deployment receipt and normal GitHub App webhook proof. No source push/merge or production change is permitted solely to force deployment while that evidence is missing.

This project remains a trilingual editorial travel portal, not a live booking/payment system. Mail delivery, real-device accessibility/screen-reader checks and image-rights review are distinct remaining acceptances.

[Full dated audit and safe next action](AGENT_HANDOFF.md).

---
