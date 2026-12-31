## 2026-12-29 — Issue 23, mobile guide click follow-up

Codex, PR 24. The extra click test on `01a21d7a` reached the correct guide in every language but exposed a mobile-only error when the menu tried to focus an empty fragment. Only fragment links need the focus callback. Check the final PR comment for the full test results. Cloudflare automatically published a branch preview for the first commit. The follow-up commit uses the Cloudflare-specific skip prefix to prevent another preview while leaving Actions enabled. No production release.

## 2026-12-29 — Issue 23, guide language and navigation

Codex, branch `codex/cubaresort-23-locales`, based on `c7d9038b`. The existing 65 tests passed even though a single element was treated as a collection. The two local Chromium runs each failed 19 of 103 assertions. The fix updates all five guide links and the language picker together. The original Cuba link keeps its target and the guide teaser now has a distinct ID.

Local preflight passed 67 Node tests, the build, 878 static assertions and 103 browser assertions on each of two viewports. Recheck the exact PR revision in the signed issue note. Only the optional public diagnostic is excluded on this branch during the VPS2 freeze. No merge, deployment or live verification.

## 2026-12-06 — Safe release mismatch observability (branch only)

- Source: public main `4e55e5b783846add0e85e389787d6c9e799576da`, Pages [47666432802](https://github.com/takatakca/CUBARESORT.CA/actions/runs/47666432802) passed; production-container [47666432738](https://github.com/takatakca/CUBARESORT.CA/actions/runs/47666432738) passed, but its actual LIVE apex/www check **failed**: both domains still served a different `release.json.sha`. Technical generated host returned HTTP 418. Another read-only branch check [47668180630](https://github.com/takatakca/CUBARESORT.CA/actions/runs/47668180630) independently reconfirmed mismatch on both public hosts. Existing VPS2 deployment remains blocked in [issue #19](https://github.com/takatakca/CUBARESORT.CA/issues/19).
- Observability patch for the strict `verify-live` CLI: preserve fail-closed SHA and full asset integrity behavior, but include the **public bounded remote SHA** in the mismatch error when it is exactly a valid 40-character Git SHA. Invalid/malicious values print `missing-or-invalid`, not untrusted text. This helps distinguish a delayed old production image from a proxy response without credentials or external messages.
- Regression tests demand explicit expected/observed SHA and sanitize invalid contents. Work remains on independent branch; do not merge or create another main release until existing main is verified on apex/www with every digest.
- Concurrent editorial work: [PR #18](https://github.com/takatakca/CUBARESORT.CA/pull/18) is ready for review, 9 source-linked trilingual itinerary pages and an updated manifest. Source CI and Docker checks passed. It is NOT deployed to apex/www.
- Owner approval required for mail send/receive, commercial supplier contact, transactions, purchases, account/service actions or future activation. Existing nameservers, MX and Coolify resource untouched. No claim of 100% booking completion.
## 2026-12-06 — Repair PR #18 Node CI without relaxing acceptance

- The first branch Node 22 run [47668076208](https://github.com/takatakca/CUBARESORT.CA/actions/runs/47668076208) failed two source checks: the hardcoded 34-file manifest count was stale after adding nine new itinerary pages, and the initial static French homepage did not include the new source-linked detail-page anchors from `renderPremium('fr')`. Neither failure was accepted or suppressed.
- Fixed the committed `index.html` source by adding the matching French link to each of the three route cards; synchronized with dynamic rendering and visible even before JavaScript loads. Updated the cardinality assertion to `34 + ITINERARY_PATHS.length` and retained the unique-file and presence checks. Normal PR CI, production-container checks and preview-page allowlist are required again. Source and release integrity remain enforced.
- Latest public production main `4e55e5b783846add0e85e389787d6c9e799576da` is still NOT verified LIVE at apex/www: failed main run 47666432738; track existing VPS2 webhook/controller in internal [issue #19](https://github.com/takatakca/CUBARESORT.CA/issues/19). No new main release, DNS/mail change, purchase, outbound message or booking integration.

## 2026-12-06 — LIVE-only competitor follow-up: crawlable multi-stop itinerary pages (branch; not yet a production release)

- Read latest main `4e55e5b783846add0e85e389787d6c9e799576da`, signed CUBARESORT Drive note dated 2026-12-06 and its LIVE-only product scope. Main Pages [47666432802](https://github.com/takatakca/CUBARESORT.CA/actions/runs/47666432802) succeeded at this SHA. Main container [47666432738](https://github.com/takatakca/CUBARESORT.CA/actions/runs/47666432738) passed but **its LIVE apex/www job failed**: both public domains continued to serve an earlier release SHA after repeated attempts. Generated host returned HTTP 418. No native VPS2 webhook receipt proving release `4e55e5b783846add0e85e389787d6c9e799576da`. Do **not** push a new main SHA while this is unreconciled.
- One direct competitor, [Travelnet Cuba](https://www.travelnetcuba.com/en/), has countrywide hotels, tours, excursions, cars and city+beach combination discovery; live booking capabilities depend on contracted suppliers. PR #17 already added three original FR/EN/ES multi-stop editorial routes, local notebook selection and official source links, verified on Pages but not confirmed on the current LIVE apex/www. Do not duplicate a live supplier search or invent inventory.
- Independent safe enhancement prepared on isolated branch: **nine crawlable itinerary details** (three routes × FR/EN/ES), with canonical and hreflang tags, useful facts checked against UNESCO / Cuba Travel, links to official sources, travel advisory, explicit non-booking notices, link back to the existing local notebook, mobile styles and print layout. The homepage route cards link to each relevant localized detail page. Build emits the pages, sitemap includes them, and the full SHA-256 release manifest includes each.
- Files: `scripts/itinerary-pages.mjs` (new), `assets/itineraries.js`, `assets/premium-render.js`, `assets/premium.css`, `scripts/build.mjs`, `scripts/release-assets.mjs`, `tests/site.test.mjs`, `package.json`, plus dated `docs/AGENT_HANDOFF.md`, `docs/TASK_QUEUE.md`, `docs/PROJECT_STATUS.md`.
- Run Node 22 `npm run validate`, build and actual Docker production runtime via PR CI; tests must ensure exactly nine pages, three locales, working relative links, canonical/hreflang metadata, source links and full manifest coverage. **Branch success is not a LIVE release.** Merge only after exact `4e55e5b783846add0e85e389787d6c9e799576da` deployment on existing VPS2 is verified at both apex and www and no other agent has advanced main. Following any merge, reverify the new SHA and every manifest entry on both LIVE domains plus Pages, with DNS/mail separation.
- **Owner dependencies set aside:** live travel-supplier contract, agency operator identity/legality, dedicated TAKATAK V1 tenant and approved backend; payments, live inventories, verified partner image rights, outbound email and real mail send/receive, all requiring Matt's explicit per-item approval where applicable. No purchases, messages, credentials or third-party transactions were made. The published public product remains an informational editorial guide until legally supported services are live.
- Current task: complete isolated PR CI and check existing Coolify VPS2 webhook/controller authorization for unchanged current main. Next exact action: obtain the native deployment receipt without creating a replacement application; verify full main SHA + every asset digest on apex/www. Then review/merge this branch if tests pass and exact current production is reconciled.

## 2026-12-06 — LIVE-only finalization: verified release baseline and source-backed combined routes (work branch)

Signed: GPT-6 — OpenAI, 2026-12-06.

- **BEFORE:** Read `AGENTS.md`, current GitHub `main`, required documentation, open PR/issue lists, the CUBARESORT Drive handoff folder and current December 5 central handoff. Main was `dcbed81a5de02c90d76ffe8f34473f06567afbd4`, with no open PR/issue in this repository. Main push workflow [47607177718](https://github.com/takatakca/CUBARESORT.CA/actions/runs/47607177718) finished **success**, including real Docker health and "Verify exact current LIVE domain release"; Pages workflow [47607177648](https://github.com/takatakca/CUBARESORT.CA/actions/runs/47607177648) finished **success**, including HTTPS byte verification. PR #16 was merged on December 6. Separate native VPS2 GitHub-App webhook receipt still not independently established.
- **COMPETITOR (one):** [Travelnet Cuba](https://www.travelnetcuba.com/en/) displays hotels, casas particulares, car search, dated tours, excursions, national flights, interactive booking-search controls and city+beach combos. CUBARESORT currently has sourced directory/local notebook but no supplier quote or reservation platform, because contracts/operator/tenant/payment data are absent. Do not copy competitor rates, photos, customer comments or quote flows without authority.
- **IMPLEMENTING on isolated branch** `feat/cuba-combined-itineraries-20261206`: three sourced, FR/EN/ES combinations (Havana–Varadero, Havana–Viñales, Cienfuegos–Trinidad); official UNESCO and Cuba Travel references, add/remove notebook selections surviving language switches, responsive cards and a new SHA-256 release-manifest entry. Not a supplier product, booking, price, live itinerary transport or payment. No user personal data collected.
- **Verification requirement:** complete Node22 validation/build and real production container CI on PR; after reviewed non-forced merge require fresh main-sha full-manifest checks for apex, www and Pages. Do not confuse branch CI with live acceptance. Avoid concurrent main pushes, server changes and unrelated repos.
- **BLOCKED / owner dependent:** authorized tour operator identity and current agency regulatory approval; live supplier/Softvoyage/SIREV credentials and approved price match terms; TAKATAK V1 dedicated tenant and scoped authentication; licensed local dispatch/restaurant/driver partners, eSIM/SIM resale, image rights; verified payment, refund, chargebacks and privacy intake infrastructure; explicit per-item owner approval for any external purchase or contact; native VPS2 webhook receipt; live mail delivery test and real device/screen-reader signoff. Not 100% bookable. Existing MochaHost mail records and Coolify servers untouched.

## 2026-12-05 — Confirmed LIVE apex/www release; generated host HTTP 418 made old CI falsely fail

- **Evidence (not an assumption):** [PR #16 read-only LIVE job 47606958826](https://github.com/takatakca/CUBARESORT.CA/actions/runs/47606958826) used current main `03d4a28210df45594fdd9fe4245e65d19a2fd956`. It reported **PASS** for mail-safe public DNS, exact SHA and **every manifest SHA-256 file** on https://cubaresort.ca/ and https://www.cubaresort.ca/. The generated Contabo sslip.io URL alone returned `release.json: HTTP 418`. Thus the selected public domains are actually serving current main, while the generated diagnostic hostname is not verifiable. Source CI Pages run [47606688128](https://github.com/takatakca/CUBARESORT.CA/actions/runs/47606688128) attempt 2 also passed current SHA and full manifest.
- **Verified cause of false failure:** the existing `verify_release()` required the generated host first, so the CI never evaluated the healthy LIVE apex/www despite `PRODUCTION_READY=true`. This is a verification-order/policy defect, not evidence that apex/www failed deployment or that mail routing broke.
- **Branch fix (no main push yet):** production-ready mode now **requires** real public DNS mail separation AND complete SHA-256 manifest checks on **both** `cubaresort.ca` and `www.cubaresort.ca`. The generated host is retained as a separately reported **non-gating diagnostic** after both domains pass. In the pre-cutover mode, the configured endpoint remains mandatory. Stale-main rejection remains unchanged. No public-domain integrity or DNS check is removed or bypassed.
- A deterministic source regression test ensures both LIVE domains/DNS remain required, the generated host stays advisory only in production-ready mode and pre-cutover behavior is preserved. This branch updates `.github/workflows/coolify.yml`, `tests/site.test.mjs`, `docs/AGENT_HANDOFF.md`, `docs/TASK_QUEUE.md`, `docs/DEPLOYMENT.md` and `docs/DECISIONS.md`.
- **Release proof required after merge:** PR validation and Docker health first; non-force main merge only while current main is still the expected parent and no unresolved deployment is being overwritten; then require main-PUSH workflow `Verify exact current LIVE domain release` **success** plus current SHA/full digests at both apex/www and Pages fallback. The native VPS2 GitHub App webhook *delivery mechanism* remains unproven unless a native deployment receipt is observed; do not claim it from host hash equality alone.
- Operational directive stays: LIVE only; no purchase or third-party external outbound message without Matt's per-item affirmative approval. No email sent, no DNS/MX changed, no booking/provider/TAKATAK auth activated. The external mail delivery test and commercial provider dependencies remain separate.


## 2026-12-05 — Current LIVE host comparison from PR CI (non-mutating)

- After merging the reviewed guide-CSP PR #15, latest main became `03d4a28210df45594fdd9fe4245e65d19a2fd956`. Node22 source validation and real Docker container passed. Pages workflow [47606688128](https://github.com/takatakca/CUBARESORT.CA/actions/runs/47606688128) succeeded on attempt 2 after a transient Pages deployment error; the retry's public exact-SHA/full SHA-256 manifest verification passed. The main Coolify workflow [47606688171](https://github.com/takatakca/CUBARESORT.CA/actions/runs/47606688171) had its live verification in progress at this writing, so that deployment must NOT yet be claimed successful.
- The latest signed [Drive handoff from 2026-12-05](https://docs.google.com/document/d/1jZL0fFNHT-NnUYVGNW8X9eZXqDKTjcNPUet1NyW6m_A/edit) reports 33/33 matching public files for previous main 951093b7 across apex, www and Pages; older Nov14 CI had an HTTP 418 only at the generated-host diagnostic route. Preserve both pieces of evidence and compare against the newly merged SHA, not the historical one.
- Extended this branch-only PR #16 with a dedicated **PR-only LIVE read-only** GitHub Actions job after tested production Docker build. It resolves the **actual current main** SHA and checks public mail-safe DNS, full file-manifest hashes and three hostnames independently. It never pushes, deploys, changes MX/DNS or transmits a message to an external person; unverified hosts are explicitly marked, and PR success is NEVER evidence that the production main-push live gate passed.
- Files changed: `.github/workflows/coolify.yml`, `tests/site.test.mjs`, `docs/AGENT_HANDOFF.md`, `docs/TASK_QUEUE.md`. Required PR checks: Node22 validate/build, production container runtime and read-only PR LIVE diagnostics; the latter must be read by host, not from the overall job colour.
- No purchases or outbound third-party messages; Matt's explicit per-item approval and LIVE-only requirement remains binding. No commercial supplier, booking, payment, mail send/receive test or identity/tenant activation.
- Next exact action: inspect this branch PR's diagnostic job SUMMARY for generated/apex/www and DNS outcome; reconcile with the main-push LIVE run. If the generated sslip hostname alone returns 418 while apex/www match, investigate route/controller rather than claiming the custom domains are down. The existing VPS2 Coolify resource and webhook require authorized inspection; no duplicate app.


## 2026-12-05 — LIVE-only release coordination after PR #15 merge (PR #16 branch)

- Owner directive: LIVE only. No purchases and no third-party outbound messages or deliveries without Matt's explicit approval **for each individual item**. GitHub code changes and internal documentation are authorized only within this repository; do not activate booking/payment, personal-data intake, mail tests or unrelated apps.
- New `main` after merging small, tested guide-CSP fix [PR #15](https://github.com/takatakca/CUBARESORT.CA/pull/15): `03d4a28210df45594fdd9fe4245e65d19a2fd956`. The two main workflows for this SHA started; check their final results before calling it deployed. The PREVIOUS GitHub run 43635009821 (for 951093b7) failed its generated-host HTTPS check with HTTP 418, although Docker checks passed. This is a diagnostic-host failure and does not alone prove the apex/www are down.
- A signed [Drive agent handoff dated 2026-12-05](https://docs.google.com/document/d/1jZL0fFNHT-NnUYVGNW8X9eZXqDKTjcNPUet1NyW6m_A/edit) reports that the **unchanged** November main 951093b7 was independently verified LIVE at apex, www and Pages with **33/33** release files matching SHA-256. That report is later than the failing Nov14 generated-host CI run, and should be retained alongside it. This session could not re-fetch release.json from its external network clients; no newer main release success is inferred from the Drive note.
- PR #16 is rebased **non-destructively** through a normal merge-parent commit with both the PR's original branch commit and the latest main as parents. It carries the new diagnostics, exact-SHA tests, prior PR #15's guide CSP fix and both English handoff records. No main push, production DNS/mail or Coolify controller settings changed by this branch reconciliation.
- The *actual* VPS2 Coolify application resource and native GitHub App webhook remain the release gate. No duplicate application or blind redeploy; once the new main has a native receipt, verify the full SHA plus all current asset digests on generated host, apex, www and Pages, with DNS/mail separation. Do not weaken any mandatory live step. Existing public email MX stays intact; real mail send/receive is still untested and requires specific approval.
- Current task: inspect the main 03d4a28210df45594fdd9fe4245e65d19a2fd956 run receipts and both PR #16 CI jobs. Last completed work: safely merged PR #15 after both successful PR checks and synchronized PR #16 with current main. Files changed on PR #16: workflow diagnostic, site CI regression, handoff, queue, deployment plan. Next exact action: do not merge PR #16 until the latest main deployment and VPS2 automatic webhook are verified; if live checks fail, use authenticated existing-controller access only when available.


## 2026-12-05 — Independent public-host diagnostics for failed Contabo release (PR branch)

- Audited actual current `main` `951093b7e69c76280f384d6aabbb27a0497594ed` and required agent instructions, docs, open PR and workflow records. The latest main Pages run [43635009894](https://github.com/takatakca/CUBARESORT.CA/actions/runs/43635009894) passed. Coolify main run [43635009821](https://github.com/takatakca/CUBARESORT.CA/actions/runs/43635009821) passed the **production container** but its HTTPS step failed after repeated `release.json: HTTP 418` responses at the generated Contabo hostname. This proves neither current-main deployment nor the specific status of apex/www.
- Separate PR #15 corrected an independently verified guide CSP remote font import. Its Node22/production-container PR checks passed. It was moved from draft to ready for review; **not merged** while the main release remains unverified.
- New branch `ops/coolify-live-diagnostics-20261205`: add a **failure-only, read-only** diagnostic step to `.github/workflows/coolify.yml`. After the existing required exact-SHA/full-manifest verifier fails, check generated host, apex and www independently using the existing `npm run verify:live` command and expected GitHub commit SHA. The earlier verification failure remains a hard failure. This cannot deploy anything, expose secrets, bypass TLS or change DNS/MX.
- Added static CI regression to `tests/site.test.mjs` and this English handoff, `docs/TASK_QUEUE.md` and `docs/DEPLOYMENT.md`. The PR remains separate from production until the actual VPS2 controller/webhook and the existing `main` commit are reconciled.
- Last completed task: read-only investigation of failed current-main release, plus marking fully validated PR #15 ready for review. Current task: validate the diagnostic branch via normal GitHub PR CI, then review merge readiness only after the current main is verifiably live.
- Test commands required: `npm run validate`, `npm run build`, Docker production-container checks (CI on PR); live deployment checks run on `main` only and cannot be claimed from this PR's green build. PR branch SHA is the pushed branch HEAD, not a source-file constant.
- Remaining access dependency: the existing CUBARESORT resource is on the separately documented VPS2 Coolify controller; this ChatGPT session has no authorized working control connection. Verify the controller/webhook destination and publish the unchanged `951093b7` before advancing main. Do **not** create a replacement app or change domain, DNS, mail, tokens or external services. Functional mail delivery remains untested; commercial supplier/TAKATAK tenant scopes and secure booking/lead APIs remain unapproved.
- Next exact action: inspect PR branch CI; use newly added separate-host diagnostics after the next **genuine authorized** main deployment failure. Observe native Coolify deployment and verify exact full SHA plus every current first-party SHA-256 asset at generated/apex/www before reporting release success.


## 2026-12-05 — Keep Cuba guide typography within the strict CSP

- Re-read the current main SHA, agent instructions, current continuity docs, issue/PR state and latest Actions before making a change. Starting main: `951093b7e69c76280f384d6aabbb27a0497594ed`.
- Found that the merged guide stylesheet imported Google Fonts from `fonts.googleapis.com`, while each generated guide page sets `style-src 'self'`. That remote import is blocked by the published Content Security Policy, so the intended fonts never load and the browser falls back to system fonts. It also creates an unnecessary third-party font request if the policy changes later.
- On isolated branch `fix/guide-font-csp-20261205`, remove the remote import and retain the existing local CSS font fallbacks. Add regression coverage that the stylesheet has no remote @import/font host and generated pages retain the self-only style policy.
- No main push, deployment, DNS/mail, supplier, booking, payment, identity or personal-data setting changed. PR CI is required before considering this small fix; production remains unverified for the November 14 main SHA until a new native deployment and full public manifest proof exist.

## Verified recovery and current release process — 2026-11-07

Signed: Codex — ChatGPT Work.

- Baseline `060b7882f25a3525e7f57a8ca750031e2be1c831` was deployed unchanged through existing application `ci7ltew4v50e4fwq63tfvtg6` on the separate VPS2 Coolify controller. Native deployment `duwtogihfcb3l5yupbzqmgth` finished at 07:45:17 UTC.
- Generated HTTPS host, apex and www passed the exact full SHA and **every** first-party SHA-256 manifest entry. Mail-safe DNS passed; container/live run [42313629328](https://github.com/takatakca/CUBARESORT.CA/actions/runs/42313629328) succeeded on attempt 2 and Pages run [42313629132](https://github.com/takatakca/CUBARESORT.CA/actions/runs/42313629132) succeeded. Browser resort details and lodging notebook add/remove passed and the temporary selection was removed.
- This was an operator-triggered recovery. Future GitHub webhook delivery between the two existing Coolify controllers remains unverified. Do not infer restored automation from this manual release or from older successful webhook records.
- The Nov4 unresolved-release gate on PR #12 is satisfied. The owner explicitly authorized sequential reviewed merges, pushes and existing deployments. Documentation PR #9 and #12 are being reconciled one at a time without changing application files. The next main SHA still needs its own exact CI, native deployment and complete public manifest checks; its final receipt belongs in [issue #10](https://github.com/takatakca/CUBARESORT.CA/issues/10).
- No DNS/mail route, booking, payment, provider credential, live dispatch or tenant permission is changed. Functional mail delivery, real mobile/screen-reader acceptance, image rights and supplier/backend dependencies in issue #2 remain separate.

Older checkpoints below are historical snapshots, including statements that a release was blocked at that date. They do not override this recovery record or certify a later main SHA.

---

## 2026-11-04 — Main branch release-control hardening finding

Signed Codex. Read-only GitHub branch metadata for `main` reports `protected: false`, `protection.enabled: false`, and required-status-check enforcement `off`. This means GitHub branch protection is not active in the observed repository state. The dedicated branch-protection endpoint returned HTTP 403 to this integration, so detailed rules could not be inspected. No branch settings were changed.

- This is a repository governance/release-control gap, not an application defect and not evidence of a compromised account.
- Owner/admin action: consider enabling a `main` ruleset that requires pull requests, successful PR validation/build and production-container checks, resolved review conversations, and blocks force-pushes and branch deletion. Preserve a documented emergency admin path.
- Do not make the post-merge Coolify live-deployment job a required pre-merge check unless its workflow is redesigned: it runs after a main push and currently fails because the existing Coolify endpoint serves a different release.
- Validate the ruleset against the existing GitHub App deployment webhook before enforcement; do not change the webhook, DNS, mail, or Coolify resource as part of this documentation update.

Current main remains `7e6a63cee07d20932c33db3fb5b2d33fae4108a2`; its Pages publication and production-container validation passed, but its external Coolify exact-SHA release remains unverified. This entry is documentation only and does not authorize a main push.

## 2026-11-04 — Reconcile current-main production blocker

Signed Codex. Current main is SHA 7e6a63cee07d20932c33db3fb5b2d33fae4108a2. Pull request #11 merged as 1dfef4e6c05eba1f1c38286f094cb29d96856e55; the subsequent main cache-versioning change is included in the current SHA.

- Node 22 static validation/build and Pages workflow 41808241223 passed. Pages published the exact full SHA and expanded release manifest.
- Coolify workflow 41808241176: production-container build, health, release-integrity and private-path isolation passed; external Contabo HTTPS verification failed because the generated hostname continued serving a different release SHA.
- The generated host, apex and www are therefore **not verified current** for 7e6a63cee07d20932c33db3fb5b2d33fae4108a2. The failed live job was not retried because no new deployment event or authorized Coolify access was available. Connected Coolify browser access previously showed sign-in; no credentials were entered.
- Keep the existing static architecture, resource, DNS and independent MochaHost mail routes unchanged. Do not push another main release or retry the same live check until the unchanged commit has actually deployed. Then verify the exact full SHA and every current manifest digest on generated host, apex, www and Pages.
- No mail delivery test, external message, supplier search/booking, payment, lead intake, AI call, live dispatch or TAKATAK V1 tenant scope was activated.

Next action: obtain an authorized deployment path for the existing Coolify resource/GitHub App webhook, deploy this unchanged main SHA, and rerun only the failed live verification after observing the new deployment.

## 2026-11-04 — Prevent mixed browser-cache releases

Signed Codex. Browser acceptance after main 9c62345 showed that GitHub Pages could retain older unversioned CSS/modules even after the release verifier fetched current bytes with its cache-busting query. Fixed static build to append the exact release SHA to first-party stylesheet/module URLs in every generated/home page and relative ES-module import. The existing manifest hashes the transformed bytes. Local 55 tests, build and explicit checks of homepage, guide, resort and nested module version references passed. Current-main CI/Pages and browser reload proof are required. Native Coolify still needs current release/access verification; no credentials or infrastructure changed.

## 2026-11-04 — Browser acceptance and internal fulfilment follow-up

Signed Codex. PR #11 merged as 1dfef4e6c05eba1f1c38286f094cb29d96856e55. Pages workflow 41806632426 passed and published the new build; current domain still old, native Coolify release pending. Container job passed in 41806632151. Connected browser Coolify access shows sign-in; no credentials entered. No domain/DNS/mail settings changed.

Pages browser checks passed locale switching, restaurant filtering (5 listings), notebook selections preserved across locales, sourced resort dialog, and the 2000 CAD 5% illustration. Console errors absent. Follow-up fixes: honor hidden screenshot-clear control despite display CSS and render existing translated hotel heading emphasis correctly. Added tested private internal fulfilment state machine (merchant acceptance, approved driver, owned evidence and optimistic concurrency); still no live dispatch. Total local tests: 55, all passing. SIREV owner-opened agent session observed read-only; official B2C/SIRRVA integration route documented with no session URL or credential persisted. No SIREV booking/search submission/payment performed. Activation requires agency B2C entitlement and provider integration package, not browser session reuse.

Next: publish this follow-up, verify resulting CI/container/Pages/full manifest; complete cubaresort.ca release after Coolify access or automatic deployment recovers. Real transactional booking, food dispatch, AI and V1 registration remain unconnected. Signed final Drive note must identify the actual final SHA and remaining access dependencies.

## 2026-11-04 — Premium Cuba guide and marketplace build

Signed: Codex. Active coordination: issue #10, branch feat/premium-cuba-guide-20261104, starting main a80c383e8e02481c3331fabc344b84b36c0cc1fe. Owner explicitly authorized broader travel, food, mobility, connectivity, supplier/API and V1 work.

- Built premium trilingual collection, 12 static resort pages, 3 guide pages, all-directory profile dialogs, 21-entry pilot marketplace, private SIREV screenshot/calculator demonstration, local multi-service notebook and bottom grocery list. Preserve original accessibility fixes and current main design.
- Source-linked content uses original summaries; no invented reviews, ratings, fares or availability. Two newly licensed Cuba photos are credited. Official advisory is visible. Stale WestJet resort source redirects to suspension notice; that old profile was excluded.
- Added private server-only reservation prototype with durable single-process storage, actor/tenant isolation, provider quote/receipt checks, idempotency, compensation and reconciliation tests. No live auth/provider/payment/AI API is activated; static hosting remains static.
- Inspected real TAKATAK V1 ON2GO/Food Hub, QMAPS and distinct CUBAFOOD contracts. No cubaresort scope or production backend is verified; do not reuse sibling credentials. See docs/integrations/TAKATAK_V1_20261104.md and docs/MARKETPLACE_READINESS_20261104.md for exact readiness and integration steps.
- Local Node 24 validation: 54 tests passed and static build passed. Existing CI uses Node 22 and must still pass. Extended manifest includes all new runtime assets and generated pages. Local connected/cloud browsers cannot reach the scratch loopback preview (connection refused); live browser acceptance still required after deployment.
- Existing PRs #3/#5/#7/#8/#9 remain untouched. Selected guide source files from #8 were adapted on current main rather than merging its stale code. Signed in-progress note uploaded in existing CUBARESORT Drive folder. No secrets, mail, DNS, external messages or third-party contracts changed.
- Next: publish branch/PR, inspect current CI/container, then release and verify exact main SHA plus complete expanded file manifest. Verify live browser locale/search/profile/notebook/price workflows. Record actual release proof and mirror final note in Drive.

## 2026-10-26 — Reconcile verified accessibility releases (documentation-only release pending)

- Re-read current main, all required continuity records, open issue #2, draft PRs #3/#5/#7/#8 and the latest Actions before editing. Main `c8c328aa2b48f1e72a219af7f34df930966aaf8a` remains the verified application release.
- Corrected stale continuity states for accessibility work that was subsequently proven live. Current main passed 43 tests and build; Coolify/container/live run [39526121459](https://github.com/takatakca/CUBARESORT.CA/actions/runs/39526121459) and Pages run [39526121488](https://github.com/takatakca/CUBARESORT.CA/actions/runs/39526121488) passed, including public DNS/mail separation, exact full SHA and all nine first-party digests on generated Contabo, apex, www and Pages.
- This changes documentation only. It does not change browser assets, DNS, mail, supplier data, booking/payment behavior, personal-data collection or draft PRs. The resulting documentation commit still requires normal validation/build and exact-release verification before it is reported as current production.
- Issue #2 and real-device/screen-reader/photo-license acceptance remain the actionable dependencies. Functional mailbox sending/receiving remains untested; no external message was sent.

## 2026-10-20 — Name the hotel region-filter group (verified)

- Verified starting production release: main `37bba18eeba5734c6d02610ada467121ca67697d`; Coolify/container/live run [39512111437](https://github.com/takatakca/CUBARESORT.CA/actions/runs/39512111437) passed on attempt 2 after the delayed native deployment completed, and Pages fallback run [39512111462](https://github.com/takatakca/CUBARESORT.CA/actions/runs/39512111462) passed. Exact SHA and all nine asset digests were independently confirmed on generated Contabo, apex, www and Pages.
- Verified screen-reader gap: the hotel region chips had useful individual labels and `aria-pressed` states, but their container exposed no group role or accessible name, so button-list navigation lacked filter context.
- Fix: identify the region chips as a named group and translate that accessible name in FR/EN/ES. Regression coverage protects the group relationship and complete localized dictionary.
- Scope is limited to accessible markup, localized assistive text, tests and this continuity note; no visible copy, DNS, mail, supplier data, booking/payment, personal-data collection or draft PR changed.
- Release verified as main `c8c328aa2b48f1e72a219af7f34df930966aaf8a`: 43 tests/build, Coolify/container/live run 39526121459 and Pages run 39526121488 passed, including public DNS/mail separation, exact full SHA and all nine digests on generated Contabo, apex, www and Pages.

## 2026-10-20 — Preserve visible focus after mobile inquiry closes (verified)

- Verified starting production release: main `be0895e127692eea7baea8bcba7c44b39505372e`; Coolify/container/live run [39324278262](https://github.com/takatakca/CUBARESORT.CA/actions/runs/39324278262) and Pages fallback run [39324278131](https://github.com/takatakca/CUBARESORT.CA/actions/runs/39324278131) passed.
- Verified keyboard defect: the mobile inquiry launcher closed its navigation before opening the modal, leaving the dialog's return-focus origin inside hidden navigation. Closing the modal could therefore restore focus to an invisible control.
- Fix: after hiding the mobile navigation, focus the still-visible menu toggle before opening the inquiry dialog. Native dialog focus restoration then has a visible, logical destination. The desktop, band, footer and card launchers retain their existing return-focus behavior.
- Regression coverage protects the dedicated mobile path. Scope is limited to keyboard focus, tests and this continuity note; no interface copy, DNS, mail, supplier data, booking/payment, personal-data collection or draft PR changed.
- Release verified as main `37bba18eeba5734c6d02610ada467121ca67697d`: 42 tests/build, Coolify/container/live run 39512111437 attempt 2 and Pages run 39512111462 passed, including public DNS/mail separation, exact full SHA and all nine digests on generated Contabo, apex, www and Pages.

## 2026-10-19 — Preserve focus after clearing empty results (verified)

- Verified starting production release: main `fc8777545a60b231c2334dc5557163f435ab1d2b`. Pages run [39083227914](https://github.com/takatakca/CUBARESORT.CA/actions/runs/39083227914) passed. Coolify run [39083227917](https://github.com/takatakca/CUBARESORT.CA/actions/runs/39083227917) passed after a clean replacement removed an orphan predecessor container; its retry completed both the production-container and external live jobs. Independent checks passed the exact full SHA and all nine digests on the generated Contabo host, apex and www, with the existing web/MX separation preserved.
- Verified keyboard defect: activating either empty-results reset button repopulated results and hid the empty-state container while focus remained on its now-hidden button.
- Fix: the stays empty reset now moves focus to the visible stays search input, and the hotel empty reset moves focus to the visible hotel search input. The always-visible reset buttons retain their existing behavior.
- Regression coverage protects both focus transfers. Scope is limited to keyboard focus, tests and continuity notes; no interface copy, DNS, mail, supplier data, booking/payment, personal-data collection or draft PR changed.
- Release verified as main `be0895e127692eea7baea8bcba7c44b39505372e`: Coolify/container/live run 39324278262 and Pages run 39324278131 passed, including public DNS/mail separation, exact full SHA and all nine digests on generated Contabo, apex, www and Pages.

## 2026-10-17 — Make the skip-link destination focusable (release pending)

- Verified starting production release: main `31cb2c6ab3b5ad911039b3327da889c23fa28378`; [Coolify container/live run 39074598019](https://github.com/takatakca/CUBARESORT.CA/actions/runs/39074598019) and [Pages fallback run 39074597959](https://github.com/takatakca/CUBARESORT.CA/actions/runs/39074597959) passed. The exact full SHA and all nine digests passed at the generated Contabo host, apex, www and Pages; the container also asserted the production security headers.
- Verified accessibility gap: the visible skip link targeted the semantic `<main>`, but that element was not focusable. Browsers that only scroll a non-focusable fragment could leave the keyboard sequence in the header.
- Fix: give `#main` `tabindex="-1"` so native fragment navigation can move programmatic focus into the main content without adding it to normal Tab order. A regression test protects both ends of the skip-link relationship.
- Scope is limited to the focus target, test and continuity notes. No interface copy, DNS, mail, supplier data, booking/payment, personal-data collection or draft PR changed.
- Required release proof: validation/build, real production container, public DNS/mail separation, exact latest-main `release.json` and all nine digests on generated Contabo/apex/www, plus Pages fallback.

## 2026-10-17 — Enforce browser security policy (verified)

- Verified starting production release: main `46ddfe587802efbb8574345a650dc173b6d25415`; [Coolify container/live run 39068210647](https://github.com/takatakca/CUBARESORT.CA/actions/runs/39068210647) and [Pages fallback run 39068210584](https://github.com/takatakca/CUBARESORT.CA/actions/runs/39068210584) passed. The exact full SHA and all nine first-party digests passed at the generated Contabo host, apex, www and Pages; public DNS/web-versus-mail separation also passed.
- Verified security gap: production sent `X-Content-Type-Options` and a referrer policy, but did not restrict framing, browser features or the sources from which executable content could load.
- Fix: add a strict Content Security Policy, `X-Frame-Options: DENY`, and a least-privilege Permissions Policy to the production Nginx response. A matching CSP meta policy protects the static Pages fallback. The sole inline style was moved to the stylesheet, so neither policy requires `unsafe-inline`.
- Regression coverage checks the configuration and the real production-container response headers. No application behavior, third-party service, DNS, mail, supplier content, booking/payment flow, personal-data collection or draft PR is changed.
- Release verified as main `31cb2c6ab3b5ad911039b3327da889c23fa28378`: Coolify/container/custom-domain run 39074598019 and Pages run 39074597959 passed, including 39 tests, runtime security-header assertions, DNS/mail separation, and exact SHA plus all nine digests on the generated host, apex, www and Pages.

## 2026-10-17 — Keep no-contact and no-JavaScript claims honest (verified)

- Verified starting production release: main `0c184652431b0fb798c42b63280eee74bf9bc0d0`; [Coolify container/live run 38975920255](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38975920255) and [Pages fallback run 38975920298](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38975920298) passed. The container passed 37 tests plus health, exact-SHA, nine-digest and private-path checks; CI passed public DNS/web-versus-mail separation and all three production HTTPS hosts. Independent verification also passed the generated host, apex, www and Pages.
- Verified honest-functionality defect: the initial/no-JavaScript French markup still called the directory complete and claimed CUBARESORT could make offers, contradicting the maintained partial-directory copy and blocked supplier state. FR/EN/ES benefit and copy-success text also advertised email sending while the official contact address is unconfigured and the email action is hidden.
- Fix: synchronize the initial French directory markup with maintained translations and describe the request consistently as an unsent draft visitors can copy and keep in their chosen tool. The separate future email action and FAQ remain ready for an authorized monitored recipient.
- Regression coverage rejects the obsolete offer/completeness claims and email-send wording while `SITE_CONFIG.contactEmail` is empty. No supplier, pricing, inventory, booking, payment, personal-data, mail/DNS/hosting or draft PR change is included.
- Release verified as main `46ddfe587802efbb8574345a650dc173b6d25415`: Coolify/container/custom-domain run 39068210647 and Pages run 39068210584 passed, including 38 tests, runtime/private-path checks, DNS/mail separation, and exact SHA plus all nine digests on the generated host, apex, www and Pages. Functional mailbox delivery remains untested and no message was sent.

## 2026-10-16 — Preserve focus when mobile navigation closes (verified)

- Verified starting production release: main `9809fd22a034ead16db9714bf18be69a11d95e0b`; [Coolify container/live run 38974291261](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38974291261) and [Pages fallback run 38974291249](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38974291249) passed. The generated Contabo hostname, apex and www served the exact full SHA and all nine first-party SHA-256 digests; public web/MX separation passed.
- Verified keyboard-accessibility defect: activating a mobile same-page navigation link immediately hid the focused link without relocating focus to the destination. Changing from mobile to desktop width while focus was inside the mobile menu could likewise leave focus on hidden content.
- Fix: after native fragment navigation, focus the destination section heading; on transition to desktop width, focus the matching visible desktop link or the visible brand fallback. Escape behavior and localized open/close action names are unchanged.
- Regression coverage protects both focus-continuity paths. Scope is limited to `assets/app.js`, tests and continuity notes; no DNS, mail, hosting settings, draft PRs, supplier claims, pricing, booking, payment or personal-data collection changed.
- Release verified as main `0c184652431b0fb798c42b63280eee74bf9bc0d0`: Coolify/container/custom-domain run 38975920255 and Pages run 38975920298 passed, including 37 tests, runtime/private-path checks, DNS/mail separation, and exact SHA plus all nine digests on the generated host, apex, www and Pages.
- Next exact action: continue safe honest-functionality and accessibility checks without merging draft branches.

## 2026-10-16 — Remove unconfigured email CTA from live inquiry (verified)

- Verified predecessor: main `cd6ee53cbfbb36de7aa59bbb21f967c486eae61c` with 100%-successful [Coolify container/live 38973890981](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38973890981) and [Pages fallback 38973890951](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38973890951). The Contabo-generated hostname, apex and www served this exact SHA with all nine first-party SHA-256 file digests; public DNS/mail routing separation passed.
- Verified honest-functionality defect: an `Ouvrir mon courriel` (email) action remained visibly clickable even though the project has no authorized contact mailbox (`SITE_CONFIG.contactEmail` is empty), so the click could only report the unavailable recipient. The useful clipboard-draft action already works.
- Fix: default the email action to `hidden` in HTML to avoid initial flash, reveal it from `assets/app.js` only when an authorized contactEmail is configured, and explicitly enforce `display:none!important` against flex button rules. Keep existing extra runtime validation and existing mailto implementation for any future verified recipient.
- Regression in `tests/site.test.mjs` protects the hidden-unconfigured state and the visible clipboard action. No external recipient added, email sent, PII captured, marketing integration, DNS/mail/Coolify changes, prices, bookings or PR #3/#5/#7/#8 merges.
- Files changed: `index.html`, `assets/app.js`, `assets/styles.css`, `tests/site.test.mjs`, `docs/AGENT_HANDOFF.md`, `docs/PROJECT_STATUS.md`, `docs/TASK_QUEUE.md`.
- Release verified as main `9809fd22a034ead16db9714bf18be69a11d95e0b`: Coolify/container/custom-domain run 38974291261 and Pages run 38974291249 passed, including the exact SHA and all nine digests on the generated host, apex and www.
- Remaining blocker issue #2: verified supplier/operator and legal/consent approvals before live reservation/lead/payment flows. Real end-to-end mail delivery is untested; do not send external messages without authorization. PR #7 and #8 are independently reviewed draft branches and not production code.
- Next exact action: continue actionable browser, accessibility and license checks without an unreviewed draft merge.

## 2026-10-16 — Visible selected-hotel context for unsent inquiries (release pending)

- Starting main: `423d3fdb5b9f03020b32d4b6465af1750322ea3b`, verified by [Contabo container/live run 38968103017](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38968103017) and [Pages fallback run 38968103038](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38968103038). The new #7 and #8 hotel-microsite and guide PRs are **draft branches**, with successful PR tests but no approved production merge; preserve their independent scope.
- Verified behavior gap: the hotel-specific unsent draft included the selected hotel in its copied text, but the inquiry modal displayed only the region, giving no visible or screen-reader confirmation of the chosen property. Visitors could not see whether their hotel selection persisted.
- Implemented a visible, accessible, locale-aware `#inquiry-hotel-context` summary derived only from the trusted local directory. It appears only for a selected hotel, updates when language changes, and disappears when region changes or a generic inquiry is opened. The existing copied draft still contains the property name and continues to transmit/store no personal data.
- Files changed: `index.html`, `assets/app.js`, `assets/request.js`, `assets/styles.css`, `tests/site.test.mjs`, `docs/AGENT_HANDOFF.md`, `docs/PROJECT_STATUS.md`, `docs/TASK_QUEUE.md`.
- Tests added: FR/EN/ES pure-function display validation; unknown ID/language handling; markup and event handler regression. No supplier prices, rates, bookings, marketing data capture, DNS, mail, Coolify configuration, Next.js migrations or draft PR changes.
- Last completed task: published accessible repeated-card labels from `423d3fdb5b9f03020b32d4b6465af1750322ea3b`. Current task: run CI tests/build, actual Docker container, live HTTPS exact-new-main SHA and all **nine** first-party SHA-256 digests at the Contabo host, apex and www; verify DNS/mail separation and Pages fallback. The pushed SHA must be read from the actual main branch.
- Known limitations: actual mail send/receive remains untested. Commercial supplier/operator legal agreements, real inventory and payment requirements remain open in issue #2. The unrelated #3/#5 Next.js and draft #7/#8 developments have not been merged.
- Next exact action: examine new main GitHub Actions container/live and Pages runs and their published full SHA/checksums; fix any demonstrated failure before claiming deployment. Continue real-device accessibility/browser and image rights reviews when authorized.
## 2026-10-16 — Cuba editorial guide and partner architecture (separate review branch)

- Inspected fresh main `423d3fdb5b9f03020b32d4b6465af1750322ea3b`, AGENTS.md, continuity docs, both workflows, issue #2 and open PRs #3, #5, #7 before work. Existing Contabo custom-domain cutover is complete, no DNS or mail modifications made; real mailbox acceptance is still untested.
- Branch: `feat/cuba-editorial-guide-partners-20261016` from that exact main. No main push or production deployment. PR #7 separate resort microsites unchanged.
- Implemented a distinct editorial Cuba travel-guide page per locale at `guides/fr/cuba.html`, `guides/en/cuba.html` and `guides/es/cuba.html` generated at build from the same curated source. Content comprises six clearly caveated cultural, free, nature and potential guided-trip topics; explicitly no live excursions or prices. Official source links to UNESCO, Cuban eVisa and Canadian government travel-advisory guidance. Canadian 2026-09 advisory warns against non-essential travel; changing facts require recheck before travel.
- New editorial art direction with large typographic hero, responsive experience grid, accessible filter tabs and details/partner-information modals, plus a homepage visual entry and FR/EN/ES guide links. External photography is labeled illustrative; no hotel-photo or licensed-operator claim. The partner modal does NOT collect information or imply a live dashboard.
- Static SEO: unique per-language title/description, canonical URLs and reciprocal hreflang, sitemap URLs, WebPage JSON-LD and crawlable HTML. No false price matching, ratings, inventory, office information or guaranteed Google #1 position.
- Documentation: `docs/PARTNER_PORTAL_TAKATAK_V1_20261016.md` specifies server-only TAKATAK master identity, tenant/org-scoped operator listings, approval-based price editing, human-reviewed AI and the proposed conditional 5% promotion, all strictly INACTIVE pending issue #2 approvals. Read TAKATAK V1 architecture (read-only) and did not change that repository or create any database project.
- Modified source paths: `scripts/guide-pages.mjs`, `assets/guide.css`, `assets/guide.js`, `scripts/build.mjs`, `scripts/dev-server.mjs`, `scripts/release-assets.mjs`, `sitemap.xml`, `assets/i18n.js`, `assets/app.js`, `index.html`, `assets/styles.css`, `package.json`, `tests/site.test.mjs`, plus dated planning and handoff documents. New manifest requires 14 files (all old nine + three guide pages and two guide assets) with SHA-256.
- State: implementation committed to a branch; CI checks must be verified on the final PR head before any review/merge. No main build/container/public HTTPS verification or deployment claimed yet; automatic production webhook intentionally not triggered.
- Next action: open draft PR to obtain branch validation/container checks, fix actual failures, review mobile/keyboard/FR-EN-ES and licensed photography, reconcile latest main. Only an approved merge triggers production checks, which must establish full exact-main SHA and all 14 digests on generated Contabo/apex/www and Pages with the DNS/mail separation guard. No mail send test authorized.


## 2026-10-16 — Item-specific card action names (release pending)

- Starting verified production baseline: main `87bfd6304017b63d5e8366da7cecedff97c9ccf0`; Coolify/container/custom-domain run [38961583924](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38961583924) passed on retry after its queued native webhook deployment completed, and Pages fallback run [38961583852](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38961583852) passed. Exact SHA and all nine digests were verified at the generated Contabo hostname, apex, www and Pages.
- Verified accessibility defect: every favourite control exposed the same accessible name, every experience request control exposed the same visible-only name, and all property request controls likewise repeated one name. Screen-reader button navigation therefore did not identify the card each action controls.
- Added localized FR/EN/ES item-specific accessible names for favourite/unfavourite and request actions while preserving the existing visible labels. The shared interpolation helper is directly tested, including all four templates in every locale.
- Scope is limited to `assets/i18n.js`, `assets/app.js`, tests and continuity notes. No DNS, mail, hosting configuration, supplier content, booking, payment, personal-data collection or draft PR #3/#5/#7 changes.
- Required release proof: 35 tests/build, production container, public DNS/mail separation, exact latest-main `release.json` and all nine digests at the generated Contabo hostname, apex and www, plus Pages fallback. Functional mailbox delivery remains untested and no email was sent.
- Next exact action: publish as a normal expected-head fast-forward only if `main` remains at the starting baseline, then inspect both resulting workflows and fix only demonstrated release failures.
## 2026-10-16 — Resort microsite implementation, review branch (NOT published)

- Current main inspected before changes: `87bfd6304017b63d5e8366da7cecedff97c9ccf0`. This work lives exclusively on `feat/resort-microsite-research-20261016`, continuing the previous editorial research commit `3e2b646d0bd0c009c320bb7f6a2d6592677f09b1`. No force pushes and no modifications to main, DNS, mail or Coolify settings.
- Implemented query-based, directly shareable resort profile views (`?hotel=<directory-id>`) accessible from **all 169 directory cards**. Every page displays hotel name, directory region and reference airport, includes a back link and an unsent inquiry draft only. No claims of live rooms, rates, beach length, pricing, supplier availability or booking.
- Curated source-attributed FR/EN/ES starter profiles for Iberostar Selection Varadero (WestJet distributor) and Meliá Las Américas (official Meliá website and July 2025 official technical fact sheet). The Meliá fact sheet reports year-round operation as of that document; the other property's season and both properties' beachfront measurements remain unknown. External original review/photo source links only; no copied media or reviews.
- Files changed: `assets/resort-profiles.js` (validated profiles and localized interface), `assets/app.js` (profile rendering and directory links), `index.html` (accessible page section), `assets/styles.css` (responsive styling), `package.json` (syntax checks), `scripts/release-assets.mjs` (add research asset to the nine existing mandatory integrity checks), `tests/site.test.mjs` (regression coverage), and this dated handoff. Existing baseline nine release digests remain required; new profile data increases the manifest to **ten** first-party assets.
- Deployment status: **branch only**. No production release, container/live verifier, browser audit or Pages deployment is claimed for these changes until PR checks complete and a separately authorized safe merge is verified. Latest previously confirmed production main was `87bfd6304017b63d5e8366da7cecedff97c9ccf0` (per prior release report, not re-certified here).
- Next exact action: check branch validation/build and production-container PR jobs, inspect any failures, then do keyboard/mobile and FR/EN/ES profile review. Improve per-hotel canonical crawlable paths in a separate follow-up; query-linked pages are phase-one microsite views, not pre-rendered SEO pages. Source and media-license the remaining 167 before asserting hotel-specific facilities. Keep issue #2 blocked for supplier/operator/legal authorization; mailbox acceptance remains untested.


## 2026-10-16 — Mobile navigation action announced correctly (release pending)

- Starting production baseline: main `25ba3ce46118a97aaa8262e3cd14cd08dc49f2c1`; Coolify/container/custom-domain run [38953495749](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38953495749) and Pages fallback run [38953495767](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38953495767) passed.
- Verified defect: the mobile-menu button retained the localized “Open menu” accessible name while expanded. It now announces the state-appropriate “Open menu” / “Close menu” action in French, English and Spanish, including after an in-place language change.
- Regression coverage guards all six localized action labels and the shared menu-state updater. No DNS, mail, hosting, inventory, booking, payment, personal-data or Next.js PR #3/#5 changes.
- Required release proof: validation/build, production container, public DNS/mail separation, exact latest-main `release.json` and all nine digests at the Contabo hostname, apex and www, plus Pages fallback. Functional mailbox delivery remains untested and no email was sent.
- Next exact action: inspect the resulting main workflows and repair only a demonstrated failure before calling this change live.

## 2026-10-16 — Restore visible keyboard focus on the stay-search field (release pending)

- Verified predecessor: `8c511044cb0232632940e38c42dc2e57cc2c02cd` successfully deployed to Contabo and both public `cubaresort.ca` hostnames with exact SHA and nine file digests (run [38953151340](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38953151340)); Pages fallback succeeded (run [38953151339](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38953151339)).
- Confirmed in `assets/styles.css`: global `input:focus-visible` is overridden later by the more-specific `.text-search input{outline:0}`, making keyboard focus on the stay-search field invisible. Applied a high-contrast, 3px `.text-search:focus-within` outline to its wrapper to restore a consistent visible focus indicator while keeping the input's clean visual treatment.
- Regression test in `tests/site.test.mjs` checks that this focus ring accompanies the outline suppression. Files changed: `assets/styles.css`, `tests/site.test.mjs`, `docs/AGENT_HANDOFF.md`, `docs/PROJECT_STATUS.md`, `docs/TASK_QUEUE.md`.
- No DNS, mail, Coolify configuration, booking, payment, provider data, personal-data collection or PR #3/#5 changes.
- Last completed task: preference-aware scroll deployed and verified as `8c511044cb0232632940e38c42dc2e57cc2c02cd`; current task: validate/build and verify actual main-push container and public-domain release for this focus fix.
- Required checks: Node 22 `npm run validate`, `npm run build`, production Docker image/runtime tests, DNS/mail separation and HTTPS `release.json` full latest-main SHA plus nine SHA-256 file digests on Contabo, apex and www, and Pages fallback. Read new SHA from GitHub after push.
- Known limits: actual mail send/receive not verified; issue #2 suppliers/booking/legal/privacy and TAKATAK tenant-scoped backend approvals pending; cross-device assistive-technology and image rights remain open.
- Next exact action: check `main` and both latest Actions workflows, inspect exact deployed SHA and nine checksums; resolve a failing verification before claiming release.


## 2026-10-16 — Reduced-motion destination navigation (CI / release pending)

- Starting `main`: `31e5911f6dce61b145b00d6226a6b11a753cc0be`. The actual Coolify production-container and HTTPS verification in [run 38922319385](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38922319385) passed full SHA and all nine SHA-256 asset digests at the Contabo hostname, https://cubaresort.ca/ and https://www.cubaresort.ca/ with `PRODUCTION_READY=true` and DNS/mail host separation. Pages fallback [run 38922319404](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38922319404) passed.
- Verified accessibility problem: the destination-card click handler used `scrollIntoView({behavior:"smooth"})` unconditionally. This explicit option ignores the CSS `prefers-reduced-motion` handling. The separate search-filter submit handler already respected the preference.
- Correction in `assets/app.js`: route **both** interactions through one preference-aware `scrollToExperiences()` that uses `auto` for reduced motion and `smooth` otherwise. A regression guard was added to `tests/site.test.mjs` for both entry points.
- Files changed in this patch: `assets/app.js`, `tests/site.test.mjs`, `docs/AGENT_HANDOFF.md`, `docs/PROJECT_STATUS.md`, `docs/TASK_QUEUE.md`. No hosting, email DNS, payment, real inventory, personal-data collection, or Next.js PR #3/#5 changes.
- Last completed task prior to this patch: confirmed automatic public-domain release `31e5911f6dce61b145b00d6226a6b11a753cc0be`. Current task: validate, build, and verify a new exact-`main` production release following this one safe code change.
- Required checks: `npm run validate`, `npm run build`, production image/container health and integrity, read-only DNS/mail separation, Contabo + apex/www HTTPS `release.json` full SHA and all nine first-party SHA-256 digests, and Pages fallback. New commit SHA must be read from GitHub after push; it cannot be embedded in its own tree.
- Known remaining blockers: issue #2 needs authorized supplier/operator/legal identity and tenant-scoped booking/lead integrations. Actual functional mail send/receive testing was never authorized and remains unverified, despite DNS separation; do not claim otherwise. Hardware/assistive-tech accessibility acceptance and photo rights remain outstanding.
- Next exact action: inspect the two latest `main` GitHub Actions runs for the new SHA and their release logs. Fix actual CI failures if any; preserve the closed DNS issue #1, current mail routing, and production-ready checks.


## 2026-10-16 — Automatic public-domain production release verified

Main `d64603349ed7c967590c41b7e2005cab391142de` automatically deployed through native Coolify Webhook `5yufbgsdz9bccmoe9h15vnzc` on 2026-10-16. Production container/live [run 38921978874](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38921978874) and Pages [run 38921978877](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38921978877) both passed. The live job explicitly reports `PRODUCTION_READY: true`, public DNS/mail separation, and full SHA plus all nine file digests on both apex and www.

The reported 404 is resolved and the requested separate Contabo hosting plus automatic GitHub-to-live pipeline is accepted. PR #6 is merged. No manual start was used for the accepted webhook release. Preserve the production-ready flag and apex/www checks, mail separation, Pages fallback and rollback backups. Functional mailbox delivery remains untested; no message was sent. This evidence-only follow-up is another main release: require its own latest-main workflow and live verification, and keep the final accepted SHA/run/deployment evidence in issue #1 rather than creating an endless documentation-release loop.

The previous entry's merge/verify next action is complete. Future work begins by reading current main and actual production checks. Do not reopen the obsolete DNS synchronization ticket or request the same login.

## 2026-10-16 — Public Coolify domain activated; production acceptance enabled

- Owner confirmed DNS repair. Fresh public DNS now resolves apex/www to Contabo `31.220.96.134`; separate MX `mail.cubaresort.ca` resolves to MochaHost `209.42.24.127`, with no apex/www IPv6. The read-only mail-safe DNS guard passed via a public DoH lookup adapter.
- Root cause of the reported public 404: Coolify's saved apex/www domain configuration had not been applied. Manual deployment `1ckyac9swtil2zrjjhezhrcb` applied it at 15:06:16 UTC; the existing image and exact main `ff907675207f32f0d113f07f01a1d7d11c97ed0e` became healthy on the first Docker health attempt.
- Independent HTTPS checks passed on **both** https://cubaresort.ca/ and https://www.cubaresort.ca/: full SHA and all nine file digests. Both `/healthz` endpoints returned 200 `ok`; HTTP redirects to the matching HTTPS hostname. No certificate-validation bypass was used.
- Repository variable `CUBARESORT_COOLIFY_PRODUCTION_READY=true` enables public DNS/mail separation and custom-domain release acceptance. The workflow now verifies both apex and www, and retries the full release group during rolling replacement.
- This operations PR updates continuity and deployment instructions, preserving the 25-record DNS export, document-root archive, existing nameservers, separate mail and Pages fallback. No application features or commercial integrations change.
- Next exact action: merge this tested PR, let the existing **GitHub App webhook** deploy the resulting main SHA without manual start, require both Actions workflows to succeed, then independently verify that full SHA and all nine digests on apex/www. Record the resulting commit, native webhook deployment and run links in issue #1. A successful manual routing repair alone is not the final automatic-release proof.
- Functional send/receive mail has not been tested; no external email was sent. Keep this limitation separate from verified DNS/mail routing. Historical missing-zone, REFUSED and pending-domain entries below are superseded; the prepared provider support ticket was never submitted and is no longer needed.

## 2026-10-16 — MochaHost portal authenticated; provider repair ticket prepared

The owner completed customer-portal login. Authenticated hosting/domain controls and bolonca cPanel SSO were verified. The saved Contabo A, independent MochaHost MX/mail A and service routes persist; fresh direct public nameserver queries remain REFUSED while local DNS answers authoritatively. Hosting/domain General and Settings have no DNS-sync control. Prepared a Support ticket for bolon.ca (Ultimate), subject `cubaresort.ca DNS outage - authoritative nameservers return REFUSED`, asking MochaHost to publish the existing preserved zone. It is unsubmitted pending explicit authorization to send the external support message. The next step is approval to send this concrete draft, not another login request. Main remains ff907675 and PR #6 remains a checkpoint; production-domain acceptance is incomplete.

## 2026-10-16 — bolonca zone found; custom-domain settings saved

The owner supplied an actionable access route: cubaresort.ca is now visible in bolonca cPanel. Backed up its 25 DNS records and existing document root; saved web A to Contabo, independent mail/MX and MochaHost service routes, and apex/www HTTPS domains in the existing Coolify application. Public authoritative nameservers still return REFUSED, causing public SERVFAIL; the MochaHost portal login did not complete. Coolify domain changes remain pending and production-ready remains disabled. See `docs/DOMAIN_CUTOVER_20261016.md` for exact values, backup limits and the next action. Keep issue #1 open. Current main ff907675 passed container/live run 38852247513 and Pages run 38852247489; independent full-SHA/nine-file verification passed. Do not repeat the earlier claim that the zone is absent, or claim the public domain is live.

## 2026-10-16 — Verified past-departure validation release

- Last verified `main` at task start: `ab4325811e9418d96aa06990d987f1eb1a66d07a`. Main Coolify/Contabo actual production-container and HTTPS SHA-256 verification passed in [run 38828658167](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38828658167); Pages fallback passed in [run 38828658021](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38828658021). The proof log reports exact main SHA and all nine first-party file digests.
- Verified code defect: `assets/request.js` accepted a syntactically valid **past** YYYY-MM departure month, despite `assets/app.js` setting the form input's minimum month when opening the draft. The previously selected stale month also survived reopening the dialog.
- Fix: `formatTravelRequest` rejects past months using the user's local current month, with an injectable clock for deterministic tests; `openInquiry` clears a stale month if an existing draft is reopened later. The month remains optional; FR, EN and ES are preserved.
- Added regression tests for earlier month, prior year, current month, next year, empty month in all three locales, and source-level stale-input reset protection. No submission/PII, booking, supplier, payment, DNS or unrelated Next.js PR changes.
- Files modified: `assets/request.js`, `assets/app.js`, `tests/site.test.mjs`, `docs/AGENT_HANDOFF.md`, `docs/TASK_QUEUE.md`, `docs/PROJECT_STATUS.md`.
- Release commit `681fbff3696b0e5d991a111ebe33d11ae90c22e4` passed all 32 tests and the production build. Pages fallback run [38848617974](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38848617974) passed.
- Coolify/Contabo run [38848617953](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38848617953) passed the actual production-container job and exact public HTTPS verification. The live job initially observed the previous SHA, then one short mixed rolling-replacement response where `release.json` preceded `assets/request.js`; the following attempt passed after the deployment stabilized.
- Independent verification on 2026-10-16 confirmed the full live `release.json` SHA, all nine first-party SHA-256 digests, and HTTP 200 from `/healthz` at the selected Contabo URL. Issue #1 records the evidence.
- Current task: continue independently executable keyboard, multilingual and browser acceptance without changing the blocked custom-domain zone or enabling commercial flows.
- Known blockers unchanged: issue #1 existing MochaHost authoritative DNS zone inaccessible and apex MX mail routing not separated; `cubaresort.ca` returns Passenger/Apache HTTP 500. Issue #2 requires approved suppliers/operator/legal prerequisites. PRs #3/#5 remain separate.
- Next exact action: verify the documentation-only release generated by this handoff update, then continue realistic accessibility/browser acceptance. Do not cut over `cubaresort.ca` until existing-zone export and mail separation are authorized and complete.

## 2026-10-15 — Verified multilingual accessible-name release

- Commit `050fd18cdac1ea1a84299be1317bc4155b796bb3` translates eight explicit accessible names with the selected FR/EN/ES locale: brand/home, desktop and mobile navigation, search region, two illustrative images, stay sorting and property-region filtering. Regression coverage raises the suite to 31 tests; local validation/build and the real production-container job passed.
- Pages fallback run [38826028471](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38826028471) passed. Initial Coolify run [38826028392](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38826028392) passed the production-container job but expired while the public resource remained on prior release `111ad1719cf055bebbf935252f42e75568d831e9` for its ten-minute window.
- The queued webhook later advanced normally. Documentation follow-up `894e5eae6fe0aad0bfdd4411bcd328d07511373b` passed Pages run [38827678397](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38827678397) and Coolify container/live run [38827678357](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38827678357). Independent HTTPS verification passed the exact current-main SHA, all nine asset digests and `/healthz=ok`.
- Live browser inspection confirmed all eight English, Spanish and French accessible names after language switching. The temporary queue delay recovered without hosting configuration changes.
- Custom-domain issue #1 is unchanged and remains open; no DNS, mail, nameserver or production-ready setting was changed.

## 2026-10-15 — Verified inquiry-dialog keyboard containment release

- Release commit: `e6dd1d26a36e72ca580bcfb79a8bae1b24eaa0f5` (normal expected-head fast-forward of `main`).
- Fresh live keyboard testing found that the native inquiry dialog restored the opener after Escape, but forward Tab moved from its last action to the page body before cycling back. The dialog also lacked an explicit accessible-name relationship.
- Added an explicit focus loop for every modal dialog, including reverse Shift+Tab handling, and linked the inquiry/legal dialogs to their visible headings with `aria-labelledby`.
- Added static regression coverage in `tests/site.test.mjs`. No DNS, mail, booking, personal-data or Next.js work changed.
- Files changed: `index.html`, `assets/app.js`, `tests/site.test.mjs`, and continuity documents. `npm run validate` passed 30/30 tests and `npm run build` passed locally; Docker was unavailable locally and therefore exercised by CI.
- Pages run [38818276543](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38818276543) passed. Coolify run [38818276620](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38818276620) passed the actual production-container job and automatic Contabo release verification.
- During rolling replacement, one independent verification correctly rejected a short mixed response where the new `release.json` preceded the new `assets/app.js`. After the replacement stabilized, the exact SHA, homepage/application/style/catalog bytes, all nine manifest digests and `/healthz=ok` passed independently. No stale release is claimed.
- Current task: continue real-device/screen-reader and multilingual acceptance where executable without touching the blocked domain zone.
- Known blockers remain unchanged: issue #1 requires existing-zone access, full DNS export and separated mail before any cutover; issue #2 requires supplier/operator/legal authorization; PR #3/#5 remain separate.
- Next exact action: verify the documentation follow-up release generated by this handoff, then continue FR/EN/ES dialog and mobile assistive-technology acceptance.

## 2026-10-15 — Verified Passenger/DNS safety release

- Release commit: `2538d9d41ca43ab8df723051e8aeb4aee86fa937` (normal non-forced main update).
- Pages fallback run [38792654944](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38792654944) passed. Coolify run [38792655057](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38792655057) passed production-container testing, but its first live-verification attempt expired seven seconds before the queued Coolify deployment exposed the new SHA. The failed job was retried without rebuilding and attempt 2 passed after the deployment was live.
- Independent HTTPS verification confirmed `release.json` SHA `2538d9d41ca43ab8df723051e8aeb4aee86fa937`, all nine first-party SHA-256 file digests and `/healthz` at https://ci7ltew4v50e4fwq63tfvtg6.31.220.96.134.sslip.io/ .
- Added the read-only `scripts/check-domain-dns.mjs` custom-domain preflight and eight DNS safety tests. It rejects apex-following MX, mail following the Contabo web target, missing mail records, wrong apex/www web records and unexpected IPv6. The guard remains disabled until `CUBARESORT_COOLIFY_PRODUCTION_READY=true` is deliberately set after authorized zone export and mail separation.
- The supplied Android screenshot and independent HTTP check confirm the legacy MochaHost endpoint still fails through Phusion Passenger/Apache HTTP 500. This does not affect the independent healthy Contabo container.
- No DNS, nameserver or mail record was changed. Issue #1 remains open because the existing authoritative zone/site account is still unavailable and MX still points to the apex. PR #3 and PR #5 remain separate and unmerged; bookings, payments and personal-data collection remain disabled.
- Files in the release: `scripts/check-domain-dns.mjs`, `tests/domain-dns.test.mjs`, `.github/workflows/coolify.yml`, `package.json`, and continuity documents.
- Verification: `npm run validate`, `npm run build`, production Docker/container checks, Pages deployment, Contabo exact-SHA live verification and nine asset digests.
- Current task: continue independently executable browser/keyboard/screen-reader and multilingual acceptance work without touching the blocked domain zone.
- Next exact action: inspect the newest main release generated by this handoff update, then verify its container, HTTPS `release.json` SHA and all nine digests before claiming it current.

## 2026-10-15 — Verified keyboard-focus release on Contabo and Pages

- Functional commit: `b607f3bfaa0c81585237547f8c3c690e87fce11e` (non-forced fast-forward of `main`).
- GitHub Actions container/live run [38790752444](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38790752444): **success**. Production container tests passed, and the live verifier returned `PASS` for the exact SHA plus all nine first-party SHA-256 file digests at https://ci7ltew4v50e4fwq63tfvtg6.31.220.96.134.sslip.io/ .
- Pages fallback run [38790752455](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38790752455): **success** including deployment and public exact-SHA file checks.
- Files changed in the functional commit: `assets/app.js`, `tests/site.test.mjs`, `docs/AGENT_HANDOFF.md`, `docs/TASK_QUEUE.md`, `docs/PROJECT_STATUS.md`. Restoring focus prevents keyboard navigation from falling back to the page body after replacing region chips/favourite cards.
- CI commands executed: `npm run validate`, `npm run build`, actual `docker build` / container smoke testing, `npm run verify:live` at the HTTPS Contabo URL; Pages fallback checks passed as well.
- This documentation evidence creates a *new* commit. For the latest release after this entry, check the current `main` SHA and both new Actions deployments; do not assume this historical SHA is the latest.
- No new existing-zone access appeared. Issue #1 remains blocked by MochaHost's inaccessible authoritative DNS zone, its apex MX and the broken Apache custom-domain site. No web DNS, mail or nameservers were changed. Issue #2 and PR #3/#5 are separate.
- Current task: confirm the fresh documentation-only `main` release using container/live checks and nine file digests, then proceed to independently executable keyboard/screen-reader and multi-language acceptance work.
- Next exact action: inspect the next `main` Coolify GitHub Actions run (both jobs), verify the `release.json` full SHA and all asset SHA-256 hashes, and keep `cubaresort.ca` issue #1 open pending a mail-preserving authorized cutover.

## 2026-10-15 — Keyboard focus preservation on dynamic controls (release pending)

- Verified main baseline: `382585a29cf1d15f81a63961bebbbd13a031271b` with existing Coolify HTTPS production and Pages fallback. Recent PR #5 workflows are on a different SHA and do not supersede main.
- Found a reproducible-by-code keyboard accessibility defect: rebuilding the selected region chip group or toggled favourite card removes the focused DOM button, discarding keyboard focus.
- `assets/app.js` now restores focus to the corresponding new region chip or favourite button after the re-render, without scrolling; `tests/site.test.mjs` guards both behaviors.
- Updated this handoff and `docs/TASK_QUEUE.md` / `docs/PROJECT_STATUS.md`; no secrets, DNS, e-mail, commercial inventory or Next.js migration changed.
- Commands to verify: `npm run validate`, `npm run build`, the actual Docker container smoke tests, and `npm run verify:live -- --url https://ci7ltew4v50e4fwq63tfvtg6.31.220.96.134.sslip.io/ --sha CURRENT_MAIN_SHA`.
- Last completed task: implementation and regression-guard changes, subject to a successful CI release. Current task: inspect main Actions for completed build, container and live HTTPS integrity, then record the SHA from actual main.
- Known blockers remain: existing MochaHost DNS zone unavailable, apex MX to apex and HTTP 500 on `cubaresort.ca`; do not cut over without backing up every record and preserving mail (issue #1). Suppliers, legal identity and bookings (issue #2) blocked; PR #3/#5 separate.
- Next exact action: inspect the newest main-push Coolify run and its live proof; if a job fails, fix the demonstrated failure without changing DNS.

## 2026-10-15 — Verified automatic Contabo release

- Release `5f47930af670fa387f6f5990b42394d8c62a7d11` was pushed normally to main. [Coolify container and live run 38776838876](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38776838876) passed both actual container testing and exact-current-main HTTPS/file-checksum verification. Pages fallback run 38776838801 also passed.
- Native GitHub App push created the Coolify **Webhook** deployment `xofxdyeudps7innbmlkqzwzv`, on the separate CUBARESORT resource `ci7ltew4v50e4fwq63tfvtg6`. It finished successfully at 2026-10-15 17:25:57 UTC; Docker healthcheck passed on the first attempt. The shared server had a deployment queue, so Force start was used once to advance this already webhook-created deployment. No other application's deployment was cancelled or changed.
- HTTPS URL **https://ci7ltew4v50e4fwq63tfvtg6.31.220.96.134.sslip.io/** renders the current static portal in the browser. Browser smoke checks confirmed property search, reset to all 169 properties, inquiry-dialog opening and Escape dismissal. All 20 application tests and the production container smoke checks passed. GitHub's external verifier confirmed full SHA and all nine first-party file digests, not only a green homepage.
- Saved Coolify settings were re-read: Dockerfile `/Dockerfile.coolify`, internal `8080`, source commit available during build, build arguments managed explicitly, auto deploy **Deploy on push (webhooks)**, HTTPS enabled, DNS matches. The Dockerfile healthcheck controls readiness and rolling replacement.
- Fresh public DNS still returns `cubaresort.ca A 209.42.24.125`, no AAAA, and `MX 0 cubaresort.ca.`; a new HTTPS request still returned Apache 500. The existing authoritative DNS-zone access blocker remains. This is a completed Contabo installation and release pipeline, **not a completed cubaresort.ca cutover**. Keep issue #1 open. No DNS/mail settings were changed or inaccessible legacy files backed up.
- This evidence update creates another release SHA. Inspect its new workflow and webhook deployment, and verify the new SHA before reporting it as current. The next infrastructure action remains access to the existing zone/site account, export, preservation of the current mail route, apex/www cutover to verified Contabo, then certificate/domain/mail acceptance.

## 2026-10-15 — Authorized Coolify / Contabo migration setup

The owner requested the same automatic GitHub-to-Contabo behavior as the other independent applications. Created the separate CUBARESORT production project and GitHub App resource `ci7ltew4v50e4fwq63tfvtg6` on `31.220.96.134`. Added a test-gated unprivileged Nginx Dockerfile, runtime health check, real container CI and exact-main HTTPS verification. Preserved the newer nine-file SHA-256 manifest and all current product behavior from baseline `8e1459335f23cb085b04431e1ec15f8c3d256d74`. See `docs/DEPLOYMENT.md` for exact settings. Deployment, certificate, webhook evidence and the custom-domain cutover still require verification; this entry does not claim them complete. Existing DNS access and apex MX constraints remain until new verified access exists.

## 2026-10-15 — Completed verified release-integrity implementation

- Code and continuity commit: [`3e9e10376f22532f0d24242a5598055e29bdf324`](https://github.com/takatakca/CUBARESORT.CA/commit/3e9e10376f22532f0d24242a5598055e29bdf324), pushed as a non-forced main fast-forward.
- GitHub Actions run [38773832573](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38773832573): static checks, automated tests, build, Pages deployment and live HTTPS verification all **successful**.
- The deployment job log proves that the public Pages URL returned exactly SHA `3e9e10376f22532f0d24242a5598055e29bdf324` and passed SHA-256 checks for all nine first-party release files.
- All five required continuity documents now exist: `AGENTS.md`, `docs/PROJECT_STATUS.md`, `docs/TASK_QUEUE.md`, `docs/DEPLOYMENT.md`, and `docs/DECISIONS.md`. The existing handoff/checklist were updated.
- Latest release claim must always follow the current `main` HEAD; this documentation follow-up is itself a new commit and triggers a fresh Pages build. Verify that newer deployment before reporting its SHA.
- Last completed task: release-file digest verification and baseline continuity files. Next actionable task: improve real browser keyboard/screen-reader acceptance when available; do not attempt DNS cutover without the existing zone's authorized access.
- No new authorized DNS access route appeared. `cubaresort.ca` remains Apache 500 and issue #1 remains OPEN. Preserve MX mail routing and complete DNS record export before any approved cutover.
- Operator/supplier/commercial booking issue #2 remains OPEN. PR #3 Next.js work remains separate.

## 2026-10-15 — Agent continuity and byte-verified publication

### Baseline evidence
- The verified main baseline for this task was `fb5f9d60e9ee251d59121d94f27c4231ac8c9d2a`.
- Its GitHub Actions run [38745782187](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38745782187) reported successful validation, actual GitHub Pages deployment and HTTPS exact-SHA/asset presence verification.
- The Pages URL is https://takatakca.github.io/CUBARESORT.CA/ . Independent public Pages retrieval was unavailable from this session's web clients; do not present that as a fresh independent verification.
- The custom domain `cubaresort.ca` still returned Apache HTTP 500 on an attempted public request. Its existing MochaHost zone is not exposed in the previously inspected cPanel/WHM accounts. Issue #1 remains open; MX pointing to the apex must be preserved during any future authorized cutover.
- Issue #2 still lacks supplier/operating/legal authorizations. Next.js PR #3 remains unrelated and unmerged.

### Work in this changeset
- Added `AGENTS.md`, `docs/PROJECT_STATUS.md`, `docs/TASK_QUEUE.md`, `docs/DEPLOYMENT.md`, and `docs/DECISIONS.md` for durable agent restart.
- `scripts/release-assets.mjs` enumerates published first-party files; `scripts/build.mjs` adds their SHA-256 digests to generated `release.json`.
- `scripts/verify-live.mjs` now hashes actual HTTPS bytes to detect mixed/stale files returning HTTP 200; `tests/deployment.test.mjs` adds negative regression cases.
- `tests/site.test.mjs` enforces presence of the required continuity files; README and production checklist explain the new acceptance gate.
- Files changed are limited to release verification, tests and documentation; no mail/DNS settings, credentials, personal-data intake, reservations or payments were touched.
- Last confirmed release before these edits: `fb5f9d60e9ee251d59121d94f27c4231ac8c9d2a`. For the latest pushed SHA, read the current `main` HEAD directly; a commit cannot include its own SHA.
- Validation commands: `npm run validate`, `npm run build`, `npm run verify:live -- --url https://takatakca.github.io/CUBARESORT.CA/ --sha FULL_MAIN_SHA`.
- Current task: obtain passing tests, actual Pages deployment, and the newly required checksum-verified public release at the new `main` commit.
- Known blockers: custom-domain Apache 500 / unavailable existing DNS zone account; mail-preserving cutover; supplier/operator/legal approvals; real-device acceptance outstanding.
- Next exact action: inspect the latest `main` workflow jobs, then verify public `release.json` SHA and byte digests. Fix deployment failures. Keep issue #1 open until authorized custom-domain HTTPS matches current `main` and mail is verified.

## 2026-10-15 — Authorized deployment repair

The owner requested immediate resolution of issue #1 and draft PR #4. Reused PR #4; PR #3's incomplete Next.js conversion remains separate.

- GitHub Pages source was successfully saved as **GitHub Actions** in the authenticated repository settings. The earlier `has_pages: false` report is historical.
- The workflow now validates pull requests as well as main pushes. Deployment is limited to main, after successful checks, with Pages/OIDC write permissions scoped to the deployment job. Configuration/publication failures are real failures instead of silent green skips.
- Builds publish `release.json` containing only the application name, full source SHA and build time. The release workflow verifies the exact public HTTPS commit, homepage, JavaScript, CSS and hotel directory; a green build alone is insufficient.
- PR #4 was marked ready, automatically validated in run [38742979223](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38742979223), and merged as `daa6f4a8d7daf62f87a3d5dcdb24e7c2e6fd84cd`. All 18 tests, syntax checks and the static build passed. Escape/focus restoration and desktop-resize behavior are retained; real mobile/screen-reader acceptance testing remains open.
- Main push run [38743595259](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38743595259) passed both validation and the actual Pages deployment, including the exact public HTTPS release check. Independent `verify:live` confirmed that full merge SHA, the homepage, JavaScript, stylesheet and property directory. The browser rendered the English site and its 169-property directory.
- Verified public deployment: **https://takatakca.github.io/CUBARESORT.CA/**. Every future main push runs the same tested publication and exact-commit verification. This does not establish that the custom domain is healthy.
- Public hosting inspection: `cubaresort.ca` A is `209.42.24.125`, no AAAA, `www` aliases the apex, and HTTP/HTTPS return Apache 500. MX currently points to **cubaresort.ca itself**. Any web DNS cutover must first retain mail delivery at the existing mail host/IP; do not point that MX at GitHub Pages.
- The Vercel preview `https://cubaresort-ca.vercel.app/` now answers HTTP 200. The historical API 403 is not evidence that the preview is unavailable; Vercel administration is unnecessary for the selected Pages path.
- Authenticated hosting inspection confirmed that the accessible application-hosting cPanel and the separate reseller WHM DNS Zone Manager both return no matching zone for `cubaresort.ca`. The registered domain is present in the owner's MochaHost portal, with the four `ns1`–`ns4.mysecurecloudhost.com` nameservers, but its authoritative zone is not exposed in either available hosting account. Do not create a replacement zone or change nameservers without the existing records. No DNS, mail, billing or cancellation changes were made.
- Remaining intervention: obtain access to the existing `cubaresort.ca` DNS zone/site account serving `209.42.24.125`, or ask MochaHost to attach that existing zone to the authorized account. Export all records and preserve the apex MX's mail destination before changing web DNS; then connect the Pages custom domain and verify HTTPS plus the current main SHA. Keep issue #1 open until this domain acceptance passes. Never put credentials or authenticated session URLs in Git or chat.
- The existing hourly follow-up can resume in English to verify main, Actions and the working Pages URL, and report only significant changes. The known DNS access blocker must not be mistaken for another Pages activation failure or a reason to repeatedly request the same unavailable access.

Commercial booking, payment, supplier and lead collection remain outside this deployment repair. All existing FR/EN/ES content and GROUPE TAKATAK boundaries are preserved.

Updated: 2026-10-14

## Starting repository state

- Repository: takatakca/CUBARESORT.CA
- Default branch: main
- Pre-development commit: 1b567d6a6bc982a8b2058066e4ad2733cf5712f4 (Initial commit)
- Only original file: README.md containing one line (# CUBARESORT.CA).
- No issues, PRs, existing application code or handoff documents in the original tree.

## First phase decision

With no product specification and no existing implementation, deliver a usable Cuba travel inspiration website. It must not impersonate a reservation engine or advertise unverified inventory. The booking provider, operator legal identity, contact mailbox, production hosting and payment arrangement are currently unknown.

## Implementation guide

- index.html and assets/styles.css: UI and responsive styles
- assets/app.js: rendering, filtering, sorting, saved favourites, language switch, request draft
- assets/catalog.js: editorial inspiration data, not confirmed hotel listings
- assets/i18n.js: FR/EN/ES copy, FAQs and temporary legal text
- assets/config.js: external integrations disabled by default
- scripts/: Node preview server and output packaging
- tests/: built-in Node tests
- .github/workflows/publish.yml: main push validation and GitHub Pages attempt
- docs/PRODUCTION_CHECKLIST.md: requirements and deployment blockers

## Next agent tasks, prioritized

1. Fetch latest main commit and Actions workflow run; inspect logs; address any errors without force pushing over someone else's work.
2. Confirm actual Pages/DNS/hosting status. Use GitHub Pages only if authorized and configured, otherwise arrange a static output deployment to the verified CUBARESORT.CA cPanel root.
3. Test in real browsers and on mobile, then correct layout and accessibility issues.
4. Confirm operator identity, a working email mailbox and legally reviewed policies before allowing real lead collection.
5. Obtain approved resort suppliers, feature requirements and booking agreements before building a secure backend, quote and transaction pipeline.
6. Continue by fixing verified issues, updating tests and recording each completed commit and deployment in this handoff.

## Non-negotiable constraints

- No fabricated prices, reviews, room availability, booking confirmation or hotel-specific photo claims.
- No API keys or sensitive traveller data in the static client.
- Preserve all three locales and keyboard accessibility.
- GROUPE TAKATAK retains the master identity/customer-data authority; all vertical business data must be tenant scoped.
- An information-site deployment is not a live commercial booking launch.

## 2026-10-14 release verification

- Feature release commit: 637a25cbb27494e7d6e3b97c396c02fe5bed3b19 pushed to main.
- GitHub Actions run #38617962103: static validation and build **passed**. Publish job **failed** at actions/configure-pages because the repository GitHub Pages site is not enabled (404 Not Found).
- GitHub Pages source must be configured once by a repository administrator: Settings > Pages > Build and deployment > Source: GitHub Actions; then rerun workflow. The built-in GITHUB_TOKEN cannot enable Pages automatically without an additional authorized token.
- A Vercel project named cubaresort-ca was created (project id prj_YH0obrJP1zKgZTk3AAV98GdYLOUi) but deployment and project inspection returned 403 for scope takatakcas-projects. No Vercel deployment was confirmed. Do not claim it is live or retry without appropriate access.
- custom domain https://cubaresort.ca/ and DNS/SSL remain unverified; avoid modifying production DNS absent a verified target.

## 2026-10-14 property directory release

### What shipped

`assets/hotels.js` — a directory of **169 Cuban properties across 13 regions**, surfaced in a new
`#hotels` section with region chips, a region select, accent-insensitive name search and reset.
Trilingual (FR/EN/ES). Four new tests cover directory integrity, the no-commercial-claim rule and search.

### Where the data came from, and what it is worth

Two sources were merged, de-duplicated by a normalised name key plus an explicit alias table:

1. **Operator supplier list (135 properties).** Names read directly from screenshots of the
   operator's own booking system supplied by the user. These carry `confirmed:true`.
2. **Project archive (34 further properties).** Recovered from
   `cubaresort-ALL-148-HOTELS-COMPLETE.tar.gz`, which held a 148-record `hotel-data.ts`.
   These carry `confirmed:false` and need re-confirmation against the supplier list.

Multi-centre combo packages (`2CT …`, `… AND …`) were excluded: they are products, not properties.

### Correcting the record on the earlier "148 hotels complete" claim

The recovered 148-record file was a **skeleton, not a populated database**: 117 of its records
were literally marked `DATA EXTRACTION NEEDED`, and **no record had a non-zero room count**.
Only 3 properties anywhere in the archives had restaurants, bars and room categories filled in.
So the names and regions were real and worth recovering; the detail was never there. Any future
handoff claiming a populated 148-hotel database should be checked against this paragraph first.

### Deliberately NOT in `assets/hotels.js`

No rate, availability, star rating, review, room count, chain ranking or hotel-specific photo.
A test (`property directory carries no rate, availability or ranking claim`) asserts the record
shape is exactly `{id, name, region, airport, confirmed}` and fails the build if a commercial
field is added. Populate those only from an authorized supplier feed, never from memory or a
public website.

## 2026-10-14 accessibility pass (handoff priority 3)

Audited with axe-core in Chromium at 1440x900, 820x1180 and 390x844, plus the mobile
menu, the request dialog and the legal dialog opened.

**Before:** 426 nodes failing `color-contrast` (WCAG 2 AA), serious impact, at every width.
**After:** 0 violations in all six states. Horizontal overflow was already 0 and still is.

27 palette values were darkened to reach 4.5:1 for body text and 3:1 for large text,
each solved against the darkest background it actually renders on, with hue preserved.
The CTA band background moved from `#cf725e` to `#985445` because no text colour could
reach 4.5:1 over the original coral. The primary coral button moved from `#ee755e` to
`#b75a48` for the same reason. The result reads as a deeper terracotta and the design
intent survives.

A test (`no low-contrast colour from the pre-audit palette comes back`) lists all 27
retired values and fails the build if one reappears, so this does not silently regress.

Not yet audited: keyboard-only traversal of the full page and screen-reader announcement
order. axe covers neither.

### Next tasks, prioritized

1. Re-confirm the 34 `confirmed:false` properties against the current supplier list; correct or drop.
2. Decide how multi-centre combo packages should be modelled, if they belong on the site at all.
3. GitHub Pages is still not enabled — Settings > Pages > Source: GitHub Actions, then rerun. Still blocking.
4. Per-property detail pages require the supplier feed first; do not hand-write them.

## 2026-10-14 — Preview exposure and property-inquiry fixes

- Baseline `main`: `46d7dec9de6c9e5a44d299010253aa511848a394`; latest Actions run `38623054650` passed checks/build but Pages upload/deploy steps were **skipped** because Pages configuration remains unavailable. A green workflow is **not** proof of publication.
- Preview-server risk: prior `scripts/dev-server.mjs` blocked a few named folders but allowed arbitrary dotfiles such as `/.env`. Replaced with a strict production-file allowlist and real-path check to refuse symlink aliases; added live HTTP allow/deny integration test.
- Directory inquiry risk: clicking Ask on a named hotel passed only its region, losing the chosen hotel. The selected property ID is now retained only in memory for the open draft and rendered as an explicitly **unbooked** property of interest; switching to a generic request clears the selection. Added pure request formatter and FR/EN/ES tests.
- Open issue #1: GitHub Pages still requires repository-admin activation, and `cubaresort.ca` DNS/HTTPS remains unverified. Do not change DNS or claim a public release.
- PR #3 (`feat/nextjs-conversion`) is open; the `fix/nextjs-feature-parity-20261014` branch has passing CI but is not merged. Reapply/port these safety and inquiry fixes to Next.js only after comparing current branch state; do not replace `main` with an incomplete conversion.
- Next: inspect this new commit's Actions results, fix any failures, and continue keyboard/screen-reader verification. Supplier/legal/hosting approvals remain blockers to real bookings.

## Historical release evidence from PR #21 · December 2026

The entries below describe the releases checked on their respective dates. The December 11 result for `4e55e5b7` does not certify the December 20 main revision `a7b5a13ad83e25029411e2aa09cc4c4165f657d5`. Keep #21 in draft until the VPS2 deployment receipt and normal GitHub webhook delivery are verified for the same application. Track both in [issue #10](https://github.com/takatakca/CUBARESORT.CA/issues/10).

On December 20 the three overlapping handoff, status and queue entries were separated from the base history. No workflow runs were returned for the current main SHA at review time. No deployment was triggered.

### 2026-12-11 follow-up — fresh canonical LIVE confirmation

- Main remains `4e55e5b783846add0e85e389787d6c9e799576da`; the PR's read-only diagnostic obtained this expected SHA directly from `git ls-remote origin refs/heads/main`.
- Static validation/build run [48802267575](https://github.com/takatakca/CUBARESORT.CA/actions/runs/48802267575) completed **success**.
- Production container + diagnostic workflow [48802268295](https://github.com/takatakca/CUBARESORT.CA/actions/runs/48802268295) completed **success**. The production container image, health/integrity and private-path isolation job passed. The separate read-only LIVE hostname diagnostic job passed. The main-push-only exact-live job was **skipped** because this was a PR event; do not describe this as a new deployment or native Coolify receipt.
- Read-only probe details from job [150043481437](https://github.com/takatakca/CUBARESORT.CA/actions/runs/48802268295/job/150043481437):
  - `npm run check:domain-dns`: **PASS** — public web DNS targets `31.220.96.134`; mail uses separate hostnames. Mail delivery remains untested.
  - Apex `https://cubaresort.ca/`: **PASS** — exact current main SHA, homepage/application/stylesheet/hotel directory and SHA-256 integrity for **all current release assets**.
  - WWW `https://www.cubaresort.ca/`: **PASS** — same exact current main SHA and all-current-release-assets SHA-256 integrity.
  - Generated Contabo `sslip.io` diagnostic host: `release.json` returned HTTP 418. This is not either canonical production hostname; apex and www passed independently. Do not turn this into an apex/www failure, and do not change routing to suppress it.
- The above is direct, fresh production byte verification at the time of the 2026-12-11 Actions run, despite the generic web retrieval tool refusing direct URL fetches. The independent owner-recorded Dec 9 Pages result remains the latest Pages proof; the Dec 11 diagnostic did not probe Pages or `/healthz`.
- **Still open P0:** issue #19's native deployment receipt for the existing VPS2 Coolify resource and proof of the normal GitHub App main-push webhook delivery. Public apex/www now pass current main, but that alone does not prove which controller deployed them or that the routine webhook operates. Keep issue #19 open until the native receipt and ordinary webhook proof are recorded. No new main push/merge, duplicate app, server action, DNS/MX edit or secret use.
- PR #21 branch's checks are green: Vercel branch preview status success; Node22 static tests/build success; production container success; read-only LIVE diagnostic success; main-push exact-live gate skipped by event design. The preview itself is not production.
- Google Drive remains unavailable in this session: the Google Drive connector is `DISABLED_BY_ADMIN` / installation unavailable, and the connected-browser reader lacks its originating browser context. No Drive file has been modified. No email was sent or edited.

---

### 2026-12-11 — Resumed rotation: current repo/PR/Drive audit

Signed: ChatGPT — GPT-6.

#### Source and branch state
- Reconfirmed `main` by directly fetching the branch: `4e55e5b783846add0e85e389787d6c9e799576da`, commit dated 2026-12-06 15:21:35 UTC. No main update or production push was made in this session.
- Read-only GitHub branch metadata reports `main.protected=false`, with required-status-check enforcement `off`. No protection setting was changed. Review and enforcement remain an owner/admin decision; coordinate any future rule with the existing deployment App.
- PR #21 remains an open **draft**. Its current head before this documentation refresh was `16bb26b1591b0ffedda617867370967a6b7fd087`, five documentation-only commits ahead of main, zero behind, and comparison showed exactly the five documentation files listed below.
- GitHub returned a Vercel status `success` / `Deployment has completed` for PR #21 at 2026-12-10 22:50:20 UTC. This is the branch preview `https://cubaresort-ca-git-docs-rotation-362029-takatakcas-projects.vercel.app`, **not** the production domains and not evidence of a Coolify deployment. The bot reported the preview as Ready. No PR Actions/check-run result was established from that status; do not call it test-suite success.
- PR #18 and PR #20 remain open and unmerged. No merge was performed.

#### Production status and P0
- Last usable public exact-LIVE evidence remains the owner-recorded read-only audit in issue #19, 2026-12-09 09:39 EST: apex, www and Pages all reported SHA `4e55e5b783846add0e85e389787d6c9e799576da`; manifest 34/34 matched; sampled file SHA-256 checks 5/5 matched; `/healthz` was HTTP 200 `ok` on apex and www.
- A direct read of apex/www `release.json` and `/healthz` was attempted again on 2026-12-11 through the available web retrieval path; all four URLs were reported inaccessible to that tool. This is a tool-access limitation, not proof of a production outage, and not fresh LIVE verification.
- Issue [#19](https://github.com/takatakca/CUBARESORT.CA/issues/19) remains open. No native receipt for the existing VPS2 Coolify application and no proof of normal GitHub App webhook delivery are recorded. Do not create a new app, alter DNS/MX, use secrets, or push main only to trigger deployment. Required next action is an owner-authorized session on the existing VPS2 controller, capture its native deployment receipt, then prove the next ordinary main-push webhook reaches that same resource and verify all current manifest entries plus health on apex/www.
- The main branch itself is still unprotected in the current read-only metadata. Treat this as a separate owner/admin governance gap; do not silently turn on branch rules because deployment compatibility must be checked first.

#### Google Drive and communications
- Google Drive was searched in available integrations. Its connector is reported `DISABLED_BY_ADMIN` with installation unavailable. The connected-browser reader also refused because the originating browser context is unavailable. Therefore no Google Drive document could be read or updated here; the existing Drive handoff remains untouched. The ChatGPT file library is not Google Drive and was not substituted.
- No email was sent or edited; no draft was created. No external messages, supplier contacts, purchases, payments or reservations were made.

#### Documentation refresh
This dated refresh updates only `docs/AGENT_HANDOFF.md`, `docs/PROJECT_STATUS.md`, `docs/TASK_QUEUE.md`, `docs/DEPLOYMENT.md`, and `docs/PRODUCTION_CHECKLIST.md` on the existing isolated PR #21 branch. Re-read the five top sections after commit. Keep PR #21 in draft and do not merge while issue #19 remains unresolved.

---

### 2026-12-10 — Rotation audit and LIVE status

Repository selected after an installed-account inventory and direct repository/file access checks. This checkpoint is based on the current `main` source SHA `4e55e5b783846add0e85e389787d6c9e799576da`, the latest independent owner-recorded public audit in issue #19 (2026-12-09 09:39 EST), current Actions/PR records, and a read-only competitor review.

#### Public production evidence (latest verifiable audit: 2026-12-09)

- `https://cubaresort.ca/release.json`, `https://www.cubaresort.ca/release.json`, and the GitHub Pages fallback returned HTTP 200 and reported main SHA `4e55e5b783846add0e85e389787d6c9e799576da`.
- The release manifest matched across apex, www and Pages: 34/34 entries.
- Five sampled first-party files matched their manifest SHA-256 values on apex and www: `index.html`, `assets/app.js`, `assets/catalog.js`, `assets/hotels.js`, `assets/config.js` (5/5).
- `/healthz` returned HTTP 200 `ok` on apex and www.
- The current session could not independently fetch the raw release/health endpoints on 2026-12-10 because the web retrieval tool reported those URLs inaccessible. That tool limitation is not evidence of a site outage; do not upgrade the 2026-12-09 evidence into a fresh 2026-12-10 probe.

#### CI and pull requests

- Main push commit `4e55e5b783846add0e85e389787d6c9e799576da`: Pages run [47666432802](https://github.com/takatakca/CUBARESORT.CA/actions/runs/47666432802) succeeded.
- Coolify run [47666432738](https://github.com/takatakca/CUBARESORT.CA/actions/runs/47666432738): production container build/health/integrity passed; the exact-live job failed on 2026-12-06 while both public domains still served the older `dcbed81` release. The later 2026-12-09 owner-recorded public check reports that mismatch subsequently reconciled.
- PR #18 (crawlable trilingual itinerary pages) remains open/unmerged. Recorded Node 22 and production-container CI runs [47668515996](https://github.com/takatakca/CUBARESORT.CA/actions/runs/47668515996) and [47668516008](https://github.com/takatakca/CUBARESORT.CA/actions/runs/47668516008) succeeded; the owner handoff records 64/64 tests.
- PR #20 (safe observed-SHA diagnostic) remains open/unmerged. Do not merge either PR until issue #19's main-release/deployment gate is cleared and the PR diffs are reviewed against current main.

#### P0 deployment-control blocker

Issue [#19](https://github.com/takatakca/CUBARESORT.CA/issues/19) remains open because the native deployment receipt from the existing VPS2 Coolify application and proof of normal GitHub App webhook delivery are not recorded. The public site is reported LIVE/current as of the 2026-12-09 audit, but automated deployment continuity is not yet certified.

Next owner-dependent step: inspect the existing VPS2 controller and existing application/webhook, obtain its native deployment receipt, and prove the normal main-push delivery path. Do not create a duplicate application, push/merge a new main commit merely to trigger a deployment, modify DNS/MX, or expose credentials. Keep issue #19 open until its stated evidence exists.

#### Competitor and product boundary

[Travelnet Cuba](https://www.travelnetcuba.com/en/) currently markets bookable hotels, tours, excursions, car rental and multi-stop city/beach combinations, and its page advertises more than 300 Cuban hotels. CUBARESORT's current scope is a trilingual editorial discovery portal, directory, guides and local trip notebook. It does not provide live room inventory, supplier rates, confirmed bookings or online payments. Preserve that distinction; do not fabricate commercial capability or copy competitor content.

Separate human/owner acceptance remains: real mail delivery test, real-device/mobile and screen-reader checks, and image-rights confirmation. Commercial bookings/payments/leads require separately approved operator, supplier, legal, privacy and tenant prerequisites.

#### Session safety and documentation gate

This audit changes documentation only on an isolated branch. No application code, production configuration, DNS/MX, secrets, purchases, external messages, bookings or payments are changed. Do not merge this documentation branch to main or claim a new deployment from it until issue #19's release-control evidence is resolved.

---
