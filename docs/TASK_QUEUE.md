## 2026-12-29 — Issue 23, guide navigation

- Review the isolated FR/EN/ES changes and exact revision tests on `codex/cubaresort-23-locales`. Keep the PR unmerged pending explicit approval.
- Production verification and delivery remain separate, blocked by the VPS2 freeze and owner authorization. See issue 19 for outstanding release evidence.

## 2026-12-06 — LIVE mismatch diagnostics (separate PR)

- P0 current main `4e55e5b783846add0e85e389787d6c9e799576da` not proven on apex/www; existing VPS2 deployment/webhook access needed; issue #19 tracks unchanged-SHA redeployment and full SHA-256 receipt.
- P1 independent diagnostic enhancement exposes only a validated *public* observed Git SHA when live verification fails; no secret-bearing server response or request data. Can be reviewed after CI but should not become a new main release while P0 remains open.
- P1 editorial source-linked nine itinerary pages pass PR checks in #18; no merge until P0 is actually LIVE.
- Owner's per-item yes required for purchases, external sends, mail tests and any commercial service/API activation.

## 2026-12-06 — Next independent work after PR #17

- **P0 LIVE blocked:** main `4e55e5b783846add0e85e389787d6c9e799576da` passed container and Pages but apex/www still served a different SHA (failed required live run 47666432738). Confirm/recover the existing VPS2 Coolify app's native GitHub push webhook and deploy the *unchanged* current main before any further main push. Do not change DNS/MX or create a duplicate app.
- **P1 prepared for review:** nine original sourced FR/EN/ES itinerary detail pages, sharing/canonical metadata, crawlable sitemap, full-manifest hashing and links from the existing notebook route cards. Branch validation only; main release later after P0.
- **Owner-dependent:** supplier/operator approvals, payment, partner/telecom/car/restaurant/transport inventory, tenant-scoped TAKATAK auth, mailbox send/receive and image rights. Matt must approve each purchase/external message; no fake products, no speculative commercial activation. This is NOT 100% bookable.

## 2026-12-06 — LIVE-only finalization checkpoint

- **Verified existing LIVE baseline:** main `dcbed81a5de02c90d76ffe8f34473f06567afbd4`, main Coolify/container/live Actions run 47607177718 success, Pages run 47607177648 success. PR #16 merged. Apex/www mandatory release SHA-256 and mail-safe DNS gate remains intact. Distinguish CI public domain success from unproven native VPS2 webhook delivery.
- **Current isolated code branch:** `feat/cuba-combined-itineraries-20261206` for 3 trilingual sourced multi-stop Cuba route collections and private notebook selection, modelled against Travelnet Cuba's city+beach combinations. Never call these confirmed booking inventory, quotes, times or transport seats; source links are editorial.
- **Next code acceptance:** PR Node22 validation and production Docker image; review diff; merge one non-forced release only after passing CI and ensuring current `main` unchanged; verify public exact SHA+every manifest byte for apex, www and Pages; record actual PR/run/commit receipt.
- **Owner/partner dependencies (not code completion):** issue #2's legal operator and travel permissions, approved supplier booking/inventory API and SIREV agent entitlements, dedicated TAKATAK V1 tenant, local restaurant/courier/licensed taxi/transport/boat/telecom partnerships, merchant payments/refunds, secure lead intake, finalized 0–5% guarantee terms, real-device accessibility/media rights, mail delivery acceptance, separately proven Coolify webhook. Until enabled, production remains a legitimate editorial guide, not a reservation engine.
- **LIVE policy:** no staging-as-live claims; no external messages or purchases without Matt's per-item approval; no made-up inventory, prices, reviews or ratings. Preserve current deployments and mail DNS.

## 2026-12-05 — Canonical LIVE release gate repaired (review branch)

- Latest existing main `03d4a28210df45594fdd9fe4245e65d19a2fd956` is independently verified via GitHub Actions: full SHA + every asset digest PASS on apex and www, mail-safe DNS PASS; generated sslip.io alone HTTP 418 (read-only PR job 47606958826).
- The previous workflow failed by requiring the **diagnostic** hostname before the actual public production domains. PR #16 now requires DNS + full exact-SHA manifest on BOTH LIVE public domains when production-ready, keeps generated host as non-gating diagnostic, and still requires generated if production is not marked ready. No integrity gate is dropped.
- P0: ensure PR Node22/container CI success, then consider reviewed main merge; after new main push, confirm actual successful public apex/www LIVE job, Pages and complete file digests. Verify native VPS2 webhook independently before claiming it is automatic. Do not make parallel main pushes.
- Matt rule: LIVE only, no purchases, no external messages per item without affirmative approval.

## 2026-12-05 — Independent LIVE evidence added to PR #16

- Branch-only read-only PR job probes actual current-main release bytes from generated Contabo, apex and www, with DNS/mail separation evidence; no deployment or message sends. CI job success is not live-release acceptance. Check per-host job summary before deciding the next fix.
- Main `03d4a28210df45594fdd9fe4245e65d19a2fd956`: Pages fallback is verified on attempt 2; Contabo main-push live gate must be checked separately. Do not merge #16 on assumption the PR's network checks repaired deployment.
- No purchases or external outreach without Matt's explicit approval per item. LIVE only; commercial integrations and real mail test remain blocked.

## 2026-12-05 — Matt's LIVE-only approval boundary and current merge

- Main `03d4a28210df45594fdd9fe4245e65d19a2fd956`: PR #15 CSP font correction merged non-forced. PR #16 is kept independent, rebased with both commit histories intact. A signed December 5 Drive handoff reports 951093b7 live on apex/www/Pages with all 33 SHA-256 digests, despite the older November 14 generated-host HTTP 418 CI failure. Neither source alone proves the **new** main is live.
- Strict operational rule: **no purchases, no outbound messages or external sends without Matt's approval for that specific item; LIVE only**. Do not activate commercial APIs, payments, email send/receive test, DNS moves or other repos.
- **P0:** obtain completed current-main GitHub CI, native VPS2 Coolify deployment receipt, generated/apex/www complete-manifest SHA verification and public mail-safe DNS; if any fails, reconcile the existing VPS2 webhook/controller without duplicate app or speculative main pushes.
- **P1:** review PR #16 independently after successful Node 22/build/production-container PR CI; it adds diagnostic evidence and never alters the failing required live gate.

## 2026-12-05 — Release gate and diagnostics follow-up

- **P0 BLOCKED — current main release verification.** Main `951093b7e69c76280f384d6aabbb27a0497594ed` passes the Docker container job and Pages fallback, but the generated Contabo host returned repeated HTTP 418 for `release.json` in run 43635009821. No current-main VPS2 deployment receipt is available here. Must verify the existing VPS2 controller and native GitHub App webhook without editing the DNS/mail or recreating the app. Do not merge/push another main release while this remains unresolved.
- **P1 READY FOR REVIEW — PR #15** removes guide Google Fonts imported against the strict self-only CSP; both PR workflows passed. This is **not** a production deployment.
- **P1 PR BRANCH — exact host diagnostics** adds read-only, failure-triggered inspection of generated host, apex and www. Existing mandatory release failure remains enforced. Validate the branch before merging and use it only to distinguish failure modes.
- **P2 BLOCKED — commercial launch** supplier/agency operator agreements, TAKATAK V1 scope, booking/lead/payment authorization, image rights and real mail sending/receiving remain distinct prerequisites.


# Active release and work queue — 2026-11-07

Signed: Codex — ChatGPT Work. Baseline main `060b7882f25a3525e7f57a8ca750031e2be1c831` passed native VPS2 deployment and all-host full-manifest verification. The earlier Nov4 release gate is satisfied. [Evidence and subsequent exact-main receipts](https://github.com/takatakca/CUBARESORT.CA/issues/10).

| Priority | Next action | Acceptance |
|---|---|---|
| Current | Reconcile documentation PR #9 and #12 sequentially; preserve dated history | Node22 validate/build and exact CI; next main deployed through existing application, full manifest on all public hosts |
| P1 | Reconcile the original GitHub App webhook with both Coolify controllers | A real future main-push event deploys the exact SHA on the live VPS2 application without manual queueing; no duplicate application or DNS/mail change |
| P1 | Reconcile remaining branches | #3/#5 require current static feature/security/release parity before any architecture replacement; #7/#8 draft research needs reconciliation with the premium work already delivered in #11/#13 |
| P1 | Browser/accessibility and source acceptance | Real mobile/screen-reader acceptance, source reconfirmation and image-license audit |
| P2 | Commercial integration dependencies in issue #2 | Approved operator/suppliers, secure backend and tenant scopes, real reservation/payment lifecycle and end-to-end verification before activation |
| Separate | Mail delivery acceptance | Authorized send/receive test; DNS alone is insufficient |

All queue snapshots below are historical, including the Nov4 instruction to stop new main releases while its deployment was unresolved.

---

# Historical release and work queue — 2026-11-04

Signed Codex. The premium-guide branch was merged in PR #11; it is no longer an active branch. Current main is SHA 7e6a63cee07d20932c33db3fb5b2d33fae4108a2. Main CI/Pages run 41808241223 passed; Coolify run 41808241176 passed the container but failed exact-public-SHA verification because the generated host served a different release. Do not push another main release until the existing Coolify deployment is corrected and the unchanged SHA plus full manifest are verified.

## Immediate safe queue

1. **P0 — Recover exact-main Coolify deployment.** Requires authorized access to the existing Coolify resource or a confirmed working GitHub App webhook event. No DNS, mail, secret, account or server mutation without explicit approval. Deploy the unchanged current SHA, then verify generated host, apex and www plus all manifest digests. Retry only the failed live job after the deployment is observed.
2. **P1 — Human browser/accessibility acceptance.** Verify FR/EN/ES, keyboard/dialog focus, responsive layouts and screen-reader names on real mobile and desktop devices. Do not infer mobile viewport acceptance from a browser that could not resize.
3. **P1 — Editorial provenance.** Reconfirm cited hotel/source details and complete the legacy image-license audit. Keep uncertain property facts explicitly unknown.
4. **P2 — Commercial activation (blocked by issue #2).** Requires legal operator identity, approved supplier agreements/sandbox, documented cancellation/refund and payment rules, and dedicated CUBARESORT V1 tenant/source registration. Until then, no live rates, availability, booking, payment, lead collection or driver dispatch.
5. **P2 — Mail acceptance (separate).** Actual send/receive is untested. Do not send an external message or change MX without explicit approval.

The 55-test local suite/build and the current-main Node 22 CI/container tests are recorded in the dated handoff. Historical completed accessibility tasks below remain completed; do not reopen them.

# Task queue — CUBARESORT.CA

Updated 2026-10-26. Always compare with the latest `main` before starting an item.

## Resort microsite expansion — 2026-10-16

- **In review branch:** `feat/resort-microsite-research-20261016` adds query-addressable localized detail views for the 169 directory entries; sourced content initially covers Iberostar Selection Varadero and Meliá Las Américas. No new backend or live-booking feature.
- **Next:** verify PR validation and production-container jobs; manually audit mobile, keyboard and FR/EN/ES; add crawlable dedicated URLs/canonicals and sitemap enumeration after review; source amenities, photos with permissions, beach-frontage measurements, seasonal operation and original review links for the remaining 167. Keep unknown facts blank until independently supported.
- **Do not unblock:** issue #2 travel supplier, legal, operator, booking and TAKATAK tenant isolation prerequisites.

## Cuba guide / partner marketplace expansion — 2026-10-16

- **In review branch:** localized professional guide layout, six sourced concepts, popup detail and filter interactions, official visa/travel-advisory links and three crawlable SEO pages; validate PR check results and manual accessibility before promoting.
- **Next independent coding:** human-reviewed operator profiles and licensed imagery; more distinct city/activity content rather than thin keyword pages; performance and browser smoke checks; carefully reconcile PR #7 resort details without overwriting its branch.
- **External operator/TAKATAK dependency:** reviewed entitlement/SSO integration contract and approved partner/legal identity before server-only dashboard, listing CRUD, price modifications or AI generation can be enabled. Issue #2 remains open. Conditional 5% match is draft policy, **not a live promotion**.

| Priority | Task | State / actual dependency | Definition of done |
|---|---|---|---|
| Done | Verify and protect published Pages release identity | **Completed** in `3e9e10376f22532f0d24242a5598055e29bdf324` (run 38773832573 passed live SHA + nine file digests) | Keep manifest and negative tests passing for future releases |
| Done | Verify automatic GitHub to Contabo releases | Queue delay recovered without configuration changes; current main `894e5eae` passed container/live run 38827678357 with exact SHA and nine digests | Keep exact-current-main container and external HTTPS verification passing |
| Done | Automatic GitHub-to-public-domain Contabo deployment — issue #1 | d646033 automatically deployed by native Webhook 5yufbgsdz9bccmoe9h15vnzc; container/live 38921978874 and Pages 38921978877 passed with production-ready true and apex/www exact SHA + all nine digests | Preserve checks; always verify newest main after subsequent releases |
| Done | Skip-link focus destination | `#main` is programmatically focusable without joining normal Tab order; main `fc877754` passed Pages 39083227914 and the successful retry of Coolify/container/live run 39083227917 | Preserve link/target regression and exact-release checks |
| Done | Empty-results reset focus | Main `be0895e12` passed container/live 39324278262 and Pages 39324278131 with exact SHA and all nine digests | Preserve regression and visible-focus behavior |
| Done | Strict browser delivery policy | CSP on production and Pages plus production framing/feature restrictions; main `31cb2c6a` passed container/live run 39074598019 and Pages 39074597959 | Preserve runtime header assertions and exact-release checks |
| Done | Honest no-contact fallback copy | Initial French directory claims and FR/EN/ES request-copy text aligned with the actual partial directory and copy-only draft; main `46ddfe58` passed run 39068210647 and Pages 39068210584 | Preserve honest copy and copy-only behavior |
| Done | Mobile navigation focus continuity | Hidden-link focus loss corrected for same-page activation and mobile-to-desktop transitions; main `0c184652` passed container, DNS/mail, all-host exact-SHA/nine-digest and Pages verification | Preserve focus behavior in browser/assistive-technology acceptance |
| Done | Disable unavailable email action | Hidden in initial HTML and CSS whenever verified recipient is unconfigured; clipboard remains usable; main `9809fd22` passed container, all-host exact-SHA/nine-digest and Pages verification | Reveal only after mailbox is explicitly authorized |
| Done | Hotel-specific inquiry clarity | Main `cd6ee53c` passed container/live 38973890981 and Pages 38973890951 with exact SHA and all nine digests | Preserve localized selected-hotel context and copy-only behavior |
| Done | Distinguishable repeated card actions | Main `423d3fdb` passed container/live 38968103017 and Pages 38968103038 with exact SHA and all nine digests | Preserve item-specific FR/EN/ES accessible names |
| Done | Reject past departure months in unsent travel drafts | Included in later exact-SHA/nine-digest verified releases, through current main `c8c328aa` | Preserve deterministic FR/EN/ES validation tests |
| Done | Reduced-motion navigation | Main `8c511044` passed container/live 38953151340 and Pages 38953151339 with exact SHA and all nine digests | Preserve both preference-aware navigation paths |
| Done | Visible keyboard focus in stay search | Main `25ba3ce4` passed container/live 38953495749 and Pages 38953495767 with exact SHA and all nine digests | Preserve the high-contrast focus-within regression |
| Done | Mobile menu action announcement | Main `87bfd630` passed container/live 38961583924 and Pages 38961583852 with exact SHA and all nine digests | Preserve FR/EN/ES state labels and language switching |
| Done | Mobile inquiry return focus | Main `37bba18e` passed container/live 39512111437 attempt 2 and Pages 39512111462 with exact SHA and all nine digests | Preserve visible return-focus target |
| Done | Hotel region-filter group name | Main `c8c328aa` passed 43 tests/build, container/live 39526121459 and Pages 39526121488 with exact SHA and all nine digests | Preserve the translated group relationship |
| P1 | Browser accessibility and multilingual acceptance | **In progress:** focus/dialog fixes and translated explicit names are deployed; `050fd18c` passed 31 tests and live FR/EN/ES label inspection, with current-main verification in run 38827678357. Real device/screen-reader acceptance remains pending. | Keyboard traversal, screen-reader dialogs/focus, desktop/mobile FR/EN/ES evidence and fixes |
| P1 | Confirm 34 archive-sourced property names | Requires authoritative current supplier data | Reconcile, update or remove unconfirmed names with provenance recorded |
| P1 | Verify photo licensing and destination specificity | Requires licensed image/usage confirmation | Replaced or documented authorized imagery and no false hotel-photo representations |
| P2 | Secure inquiry delivery | **Blocked**: verified operator and support mailbox, consent policy and endpoint | Reviewed consent, spam protection, tenant-scoped secure API, data lifecycle, delivery errors and tests |
| P2 | Live booking, price, inventory and payment | **Blocked**: approved supplier agreements, licenses, legal/payout decisions | Server-side integration, real availability, verified quotes, reservations, cancellation/payment and end-to-end acceptance |
| Separate | PR #3 Next.js conversion | Not part of the production repair; incomplete and unapproved | Separately reviewed against current static feature parity and architecture before any merge |

## Order of work
1. Hosting cutover and automatic-release acceptance are complete. Keep the latest evidence-only follow-up verified and record its actual production SHA/run in issue #1.
2. Preserve the completed domain routing, original DNS backup and independent MochaHost mail routes. Future changes must retain public DNS/mail and apex/www release checks.
3. Functional mailbox send/receive is a separate untested acceptance item; do not infer it from DNS success or send messages without authorization.
4. Continue authorized accessibility work only after the requested hosting acceptance is complete. Commercial booking and personal-data collection remain blocked by issue #2.

Completed tasks should be recorded in `docs/AGENT_HANDOFF.md` with the actual commit and Actions run IDs, not just moved between headings.

## Historical release evidence from PR #21 · December 2026

The entries below describe the releases checked on their respective dates. The December 11 result for `4e55e5b7` does not certify the December 20 main revision `a7b5a13ad83e25029411e2aa09cc4c4165f657d5`. Keep #21 in draft until the VPS2 deployment receipt and normal GitHub webhook delivery are verified for the same application. Track both in [issue #10](https://github.com/takatakca/CUBARESORT.CA/issues/10).

### 2026-12-11 follow-up — refreshed public LIVE result

The read-only diagnostic in workflow [48802268295](https://github.com/takatakca/CUBARESORT.CA/actions/runs/48802268295), job [150043481437](https://github.com/takatakca/CUBARESORT.CA/actions/runs/48802268295/job/150043481437), now verifies:
- **Apex:** exact current main `4e55e5b783846add0e85e389787d6c9e799576da` plus every current first-party SHA-256 asset — PASS.
- **WWW:** same exact main SHA and all current first-party SHA-256 assets — PASS.
- **Mail-safe public DNS preflight:** PASS; mail remains separate from web.
- **Generated sslip.io diagnostic host:** HTTP 418. It is a separate diagnostic route, not apex or www.
- **Node22 source validation/build:** [48802267575](https://github.com/takatakca/CUBARESORT.CA/actions/runs/48802267575) success. **Production container and PR read-only diagnostics:** run 48802268295 success. Its main-push-only exact-live job was skipped for the PR event.

1. **P0 — Native VPS2 deployment receipt + ordinary webhook proof.** The canonical public site now passes exact-SHA/full-manifest verification, but issue #19 stays open pending the native receipt from the existing Coolify VPS2 application and proof that a normal GitHub App main-push event reaches/deploys that same resource. Do not create a second app, use secrets, alter DNS/MX, or merge/push main just to force this test.
2. **Hold PRs #18/#20 and keep #21 a draft.** PR #21 documentation branch now has green Node22/build and container/read-only-LIVE workflows; this is not the required main-push deployment acceptance. The exact-live job being skipped on PR events is expected.
3. **P1 — main-branch governance.** Current GitHub metadata reports `main.protected=false` and required checks off. Owner/admin review must account for the existing deployment App before any rules change.
4. **P1 — human acceptance.** Real-device/mobile, screen-reader and image-rights/source reconfirmation remain separate.
5. **Separate — mail.** DNS separation passes; actual mail send/receive remains untested. No test email without explicit approval.
6. **Separate — commercial scope.** Portal remains editorial only. Do not activate supplier bookings, prices, payment or personal-data capture without approved operator, supplier, legal, privacy and tenant controls.
7. **Google Drive synchronization.** Still blocked: the Google Drive integration is disabled by admin and installation is unavailable. GitHub notes were updated; no Drive update is claimed.

---

### 2026-12-11 — Active continuation queue

1. **P0 — Existing Coolify VPS2 receipt + ordinary webhook proof (owner-gated).** Issue [#19](https://github.com/takatakca/CUBARESORT.CA/issues/19) stays open. Public current-SHA evidence is the owner-recorded Dec 9 read-only audit (apex/www/Pages same SHA `4e55e5b783846add0e85e389787d6c9e799576da`; manifest 34/34; sampled SHA-256 5/5; apex/www health 200). Required: authorized access to the existing VPS2 controller, native deployment receipt tied to current main, then a normal main-push webhook receipt proving automated delivery to that same resource. Recheck full manifest + health after deployment. No duplicate app, DNS/MX edit, secret use or speculative main push.
2. **Hold PR #18 and #20.** Both remain open/unmerged pending issue #19's release-control gate and normal review.
3. **PR #21 — documentation-only draft.** The PR preview has a Vercel `success` status but this is not production and does not prove GitHub Actions tests. Keep draft/unmerged while #19 is open. It contains only the five project continuity notes.
4. **P1 — main-branch governance.** Current GitHub read-only metadata reports `protected=false` and required checks off. Owner/admin review is needed; verify compatibility with the existing Coolify GitHub App before enforcing rules. No change made.
5. **P1 — human acceptance.** Real-device/mobile and screen-reader checks plus image-rights/source reconfirmation remain separate.
6. **Separate — mail.** End-to-end mail send/receive has not been tested. No test email without explicit per-item approval.
7. **Separate — commercial activation.** The portal remains editorial only. Approved operator/supplier/legal/tenant/privacy/payment controls are required before live quotes, bookings, payment or lead collection.
8. **External handoff copy.** Google Drive notes are not synchronized in this session: the Google Drive connector is disabled by admin and its installation is unavailable. Do not represent GitHub updates as Drive updates; retry only when the authorized Drive integration is available.

Latest raw endpoint reads attempted on 2026-12-11 via the web tool were inaccessible; this is not an outage finding and not a fresh LIVE pass.

---

### 2026-12-10 — Current LIVE queue

1. **P0 — Close deployment-control evidence, not the public-site release.** Public main `4e55e5b783846add0e85e389787d6c9e799576da` was independently reported LIVE/current on 2026-12-09 (apex/www/Pages same SHA; 34/34 manifest matches; five sampled SHA-256 files and both health checks passed). Issue #19 remains open for the native VPS2 Coolify deployment receipt and proof of normal GitHub App webhook delivery. Owner-authorized access to the existing controller is required. No duplicate app, DNS/MX edit, secret handling or speculative main push.
2. **Hold PRs #18 and #20.** Both remain open and unmerged pending issue #19's release-control evidence and normal review. PR #18 has recorded passing Node22/container checks; PR #20 adds safe observed-SHA diagnostics without changing the release integrity gate.
3. **P1 — Human acceptance.** Real mobile/device and screen-reader checks, image/license review and source reconfirmation remain open.
4. **Separate — Mail.** End-to-end mail send/receive has not been tested. No test email without per-item approval.
5. **Separate commercial scope.** The current site is editorial only. Operator/supplier/legal/tenant/privacy/payment approvals are required before booking, payment or lead collection.

The latest direct endpoint retrieval attempted in this session (2026-12-10) was refused by the web tool; this is not evidence of an outage. The last usable read-only exact-live evidence is the 2026-12-09 owner audit in issue #19.

---
