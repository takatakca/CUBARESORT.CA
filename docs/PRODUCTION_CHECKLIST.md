# Current release acceptance — 2026-11-07

Signed: Codex — ChatGPT Work. Evidence: [handoff](AGENT_HANDOFF.md) and [issue #10](https://github.com/takatakca/CUBARESORT.CA/issues/10).

- [x] Baseline `060b7882f25a3525e7f57a8ca750031e2be1c831` deployed on the existing separate VPS2 application; native deployment finished 07:45:17 UTC.
- [x] Full SHA and every current manifest digest passed on generated host, apex and www; Pages/container checks and mail-safe DNS passed.
- [x] Resort dialog and lodging notebook add/remove checked in the browser; temporary selection removed.
- [ ] Fresh exact CI/deployment/full-manifest receipt for the next documentation merge (record in issue #10).
- [ ] Reconcile and prove future GitHub webhook delivery; recovery was operator-triggered.
- [ ] Functional mail delivery, real-device/screen-reader acceptance, image rights and commercial/provider dependencies.

All checklist snapshots below are historical. No commercial feature was activated by the recovery.

---

# CUBARESORT.CA — Production checklist

Updated: 2026-11-04. Current scope: **static inspiration portal, not a live booking service**.

## Repository release-control observation — 2026-11-04

- [ ] Owner/admin review of GitHub `main` branch protection. Read-only branch metadata currently reports `protected: false`, `protection.enabled: false`, and required-status-check enforcement `off`.
- The dedicated branch-protection endpoint returned HTTP 403 to this integration; detailed rules are not visible here. No branch settings were changed.
- Recommended owner/admin hardening: require pull requests and passing PR validation/build plus production-container checks; resolve review conversations; block force-pushes and branch deletion; document a controlled emergency admin bypass.
- Keep the post-merge Coolify exact-live check as a release gate rather than a pre-merge required check unless the workflow is redesigned. It runs after main pushes and currently fails because the existing Coolify endpoint serves a different release.
- Confirm the ruleset does not interfere with the existing GitHub App deployment webhook before enabling enforcement.

## Latest-main acceptance checkpoint — 2026-11-04

- [x] Current main SHA recorded: 7e6a63cee07d20932c33db3fb5b2d33fae4108a2.
- [x] Node 22 static validation/build and Pages deployment passed in run 41808241223.
- [x] Production Docker image, health, release-integrity and private-path isolation passed in the container job of run 41808241176.
- [ ] Generated Contabo hostname exact-main HTTPS release — **failed**; it served a different SHA.
- [ ] Apex and www exact-main HTTPS plus every expanded manifest digest — **not verified current**.
- [ ] Authorized Coolify/GitHub App deployment intervention and observed deployment of the unchanged SHA.
- [ ] Retry the failed live-verification job only after the exact deployment is observed.
- [ ] Human real-device/screen-reader and remaining image/source-license acceptance.
- [ ] Functional mailbox send/receive test (no email sent; DNS success alone is insufficient).
- [ ] Supplier, legal operator, payment and CUBARESORT-specific V1 scope approvals before any commercial activation.

Do not push another main release while the current deployment is unresolved. Keep the independent MochaHost mail routes and DNS unchanged.

Updated: 2026-10-16. Current scope: **static inspiration portal, not a live booking service**.

## Current hosting acceptance — 2026-10-16

- [x] Existing bolonca DNS zone and confirmed document root backed up.
- [x] Apex/www publicly resolve to Contabo 31.220.96.134, without web AAAA.
- [x] Independent MX/mail A and MochaHost service routes preserved; cPanel Local Mail Exchanger.
- [x] Coolify pending domain routing applied; Docker healthy, valid apex/www HTTPS, HTTP redirects and /healthz=ok.
- [x] Both domains passed full ff907675 SHA and all nine asset digests independently.
- [x] Production-ready Actions flag enabled; workflow requires public DNS/mail separation and both production HTTPS hostnames.
- [x] Operations merge d646033 deployed through native Webhook 5yufbgsdz9bccmoe9h15vnzc without manual start; container/live 38921978874 and Pages 38921978877 passed, including real DNS and both public HTTPS full-SHA/nine-digest checks. Reverify later main releases.
- [ ] Functional mailbox send/receive test (no email sent; DNS success alone is insufficient).

Historical deployment entries below describe earlier checkpoints and do not override the current cutover record.

## Implemented in code

- [x] Responsive static site and baseline keyboard accessibility
- [x] FR / EN / ES translations
- [x] Six Cuba destinations, nine editorial inspirations
- [x] Search, filters, sorting and sharable URL states
- [x] Browser-local favourites and language preference
- [x] Trip request draft and clipboard export (no private data sent)
- [x] Pricing/availability disclaimers, baseline privacy and terms
- [x] GitHub Pages build and publication workflow
- [x] Zero-dependency Node development server and automated code tests

## Accessibility follow-up (2026-10-15)

- [x] Region-chip and favourite-card keyboard focus restoration implemented on `main`; `b607f3bf` verified by Contabo workflow 38790752444 and Pages workflow 38790752455.
- [x] Inquiry/legal dialog accessible names and forward/reverse Tab containment verified in `e6dd1d26`; Contabo run 38818276620 and Pages run 38818276543 passed, followed by independent exact-SHA/nine-digest/health checks.
- [x] Explicit brand/navigation/search/image/filter names now follow FR/EN/ES in `050fd18c`; 31 tests, build, Pages and the production-container job passed.
- [x] Queued Coolify deployment recovered without configuration changes; current main `894e5eae` passed run 38827678357, independent exact-SHA/nine-digest verification and `/healthz=ok`.
- [ ] Real keyboard traversal, mobile assistive technology and screen-reader acceptance in FR/EN/ES.

## Historical Contabo deployment — 2026-10-15 (superseded by the 2026-10-16 domain cutover and the current-main checkpoint above)

- [x] Separate CUBARESORT Coolify resource on Contabo 31.220.96.134, internal port 8080.
- [x] Existing authorized GitHub App, main-push deployment webhook enabled.
- [x] All 20 application tests, final production image smoke test, runtime health and private-path isolation passed.
- [x] Actual Coolify webhook deployment xofxdyeudps7innbmlkqzwzv succeeded and became healthy at 17:25:57 UTC.
- [x] External HTTPS exact commit and nine-file SHA-256 verification passed for 5f47930 in run 38776838876.
- [x] Browser rendered https://ci7ltew4v50e4fwq63tfvtg6.31.220.96.134.sslip.io/ .
- [ ] Existing-zone access, mail-preserving DNS cutover, cubaresort.ca certificate and current-main/domain/email acceptance. The domain still points to MochaHost and returns 500.

## Release-integrity enhancement (2026-10-15)

- [x] Build stamps a SHA-256 manifest for the homepage and the required first-party assets.
- [x] Live verifier checks fetched bytes against manifest to reject stale/mixed deployments with HTTP 200.
- [x] Regression tests cover wrong SHA, corrupt/missing manifest, stale 200 OK JavaScript and missing CSS.
- [ ] Confirm the new main workflow and exact byte-verified Pages SHA; record the run in handoff.

## Historical pre-cutover checklist — 2026-10-15 (superseded by the 2026-10-16 cutover)

The unchecked domain/zone items below describe the pre-cutover state and are not current blockers. Current production acceptance is tracked in the 2026-11-04 checkpoint at the top of this file; do not use these historical checkboxes to infer today's state.

## Verification still required

- [x] GitHub Actions validation and build passed on commit 637a25c (run 38617962103)
- [x] GitHub Pages is configured with GitHub Actions as publication source (saved 2026-10-15)
- [x] Published Pages URL serves working site: https://takatakca.github.io/CUBARESORT.CA/; run 38743595259 deployed and independently verified full commit daa6f4a8d7daf62f87a3d5dcdb24e7c2e6fd84cd
- [x] cubaresort.ca DNS and ownership inspected: MochaHost domain present, apex 209.42.24.125, MX points to apex; neither accessible hosting account exposes its DNS zone
- [ ] Obtain the existing cubaresort.ca zone/site account and export records before a mail-preserving cutover
- [ ] HTTPS on cubaresort.ca validated with matching certificate
- [ ] Production domain points to verified static deployment
- [ ] Chrome, Firefox, Safari, Android/iOS smoke tests
- [ ] Keyboard, screen reader, mobile menus and all locales tested
- [ ] Verify stock-photo availability, rights, link targets and performance

## Before real leads or bookings

- [ ] Confirm registered business/operator name and official contact
- [ ] Configure a monitored verified email in assets/config.js
- [ ] Implement consent, spam protection, backend security and retention/deletion before collecting visitor information
- [ ] Replace placeholder privacy and terms with legally reviewed versions
- [ ] Verify destination and resort information and authorized images
- [ ] Review Canadian/Quebec travel agency and consumer protection requirements
- [ ] Confirm entry requirements only through authoritative sources
- [ ] Contract approved hotel/booking supplier and connect live APIs securely
- [ ] Implement verified quote, reservation, cancellation and payment lifecycle
- [ ] Integrate GROUPE TAKATAK tenant-scoped identity/lead services; never duplicate master CRM
- [ ] Add monitoring, incident response and successful end-to-end tests

## Hosting alternatives

**GitHub Pages:** GitHub Actions publishes static dist output once Pages source and permissions are configured. DNS and certificate are separate operator steps.

**MochaHost/cPanel:** Build dist in CI, upload only dist to the domain's confirmed document root. Verify SSH host key and an explicitly authorized deployment key before adding a deployment action. Do not inherit paths and credentials from another TAKATAK service.

**Release rule:** A live informational website must not be described as live bookable inventory or a complete commercial booking integration.

## Security and request-draft improvements (2026-10-14)

- [x] Preview HTTP server restricts routes to production static assets and rejects hidden/repository files; integration test covers `.env` and internal paths.
- [x] Property-specific request draft includes the selected hotel name with an explicit *not booked* label, while generic requests clear that selection.
- [x] PR #4 automatic validation (38742979223) and merged main publication (38743595259) passed, including 18 tests and the exact public HTTPS SHA/assets check.
- [x] GitHub Pages upload and deploy actually succeeded. The custom domain remains blocked by access to its existing DNS zone and still returns Apache HTTP 500; this is not a completed custom-domain launch.

## Historical release evidence from PR #21 · December 2026

The entries below describe the releases checked on their respective dates. The December 11 result for `4e55e5b7` does not certify the December 20 main revision `a7b5a13ad83e25029411e2aa09cc4c4165f657d5`. Keep #21 in draft until the VPS2 deployment receipt and normal GitHub webhook delivery are verified for the same application. Track both in [issue #10](https://github.com/takatakca/CUBARESORT.CA/issues/10).

### 2026-12-11 follow-up — canonical LIVE probe results

- [x] Expected main SHA obtained from the live Git ref: `4e55e5b783846add0e85e389787d6c9e799576da`.
- [x] Apex `https://cubaresort.ca/`: exact current SHA + all current first-party release-asset SHA-256 hashes passed in read-only job [150043481437](https://github.com/takatakca/CUBARESORT.CA/actions/runs/48802268295/job/150043481437).
- [x] WWW `https://www.cubaresort.ca/`: same exact current SHA + all current first-party release-asset SHA-256 hashes passed.
- [x] Public DNS preflight passed; web host target `31.220.96.134`, mail kept on separate hostnames.
- [x] Node22 validate/build run [48802267575](https://github.com/takatakca/CUBARESORT.CA/actions/runs/48802267575) passed.
- [x] Production container and read-only PR diagnostic workflow [48802268295](https://github.com/takatakca/CUBARESORT.CA/actions/runs/48802268295) passed.
- [ ] Native deployment receipt from the existing VPS2 Coolify application.
- [ ] Evidence that normal GitHub App main-push webhook delivery reaches/deploys the existing VPS2 resource.
- [ ] Fresh Pages exact-SHA check (latest owner-recorded evidence remains Dec9; this Dec11 diagnostic did not probe Pages).
- [ ] `/healthz` fresh check (this diagnostic was release/manifest/DNS only; latest evidence remains Dec9).
- [ ] Actual mail send/receive acceptance.
- [ ] Real-device/mobile and screen-reader acceptance, image-rights/source reconfirmation.
- [ ] Owner/admin review of unprotected main branch status before any ruleset change.
- [ ] Google Drive synchronization; connector remains disabled by admin and installation unavailable.

Generated sslip.io diagnostic host returned HTTP 418, while canonical apex and www passed; do not treat that separate route as a canonical-site failure. The exact-current-main job was skipped because the Actions event was a PR; the completed read-only PR diagnostic did not deploy anything. Keep issue #19 open until the native receipt and ordinary webhook proof exist.

---

### 2026-12-11 — Latest acceptance snapshot

- [x] Main SHA directly fetched: `4e55e5b783846add0e85e389787d6c9e799576da`; no main update or production change made in this session.
- [x] Latest usable public LIVE audit (owner-recorded 2026-12-09 09:39 EST in issue #19): apex/www/Pages same SHA; 34/34 manifest matches; 5/5 sampled first-party file SHA-256 checks; apex/www `/healthz` returned HTTP 200 `ok`.
- [x] PR #21 docs-only Vercel branch preview status returned success; it is explicitly not production.
- [ ] Fresh public apex/www `release.json`, full manifest and health probe. Attempts on 2026-12-11 were inaccessible through the web retrieval tool; this is unverified, not a failure result.
- [ ] Native VPS2 Coolify deployment receipt for current main.
- [ ] Proof the ordinary GitHub App main-push webhook deploys to that same existing VPS2 resource.
- [ ] Real-device/mobile and screen-reader acceptance.
- [ ] Image-rights and source reconfirmation.
- [ ] Functional mail send/receive test (not attempted; no email sent).
- [ ] Operator/supplier/legal/privacy/tenant acceptance before any commercial booking, payment or personal-data flow.
- [ ] Google Drive note synchronization. Connector reports `DISABLED_BY_ADMIN` / installation unavailable; browser context could not be accessed. GitHub update is not a Drive update.
- [ ] Owner/admin review of GitHub `main` protection; read-only branch metadata reports `protected=false` and required-status-check enforcement off. No policy change made.

Keep PRs #18/#20 unmerged and PR #21 in draft until issue #19's deployment-control gate is satisfied. No main push to provoke deployment, no duplicate application, no DNS/MX or Coolify config edits, no secret handling or external messages.

---

### 2026-12-10 — Latest LIVE acceptance snapshot

- [x] Public apex and www reported serving current main `4e55e5b783846add0e85e389787d6c9e799576da` by the independent read-only audit recorded in issue #19 on 2026-12-09 09:39 EST.
- [x] GitHub Pages fallback reported serving the same full SHA.
- [x] Full current release manifest matched across apex, www and Pages (34/34 entries).
- [x] Five sampled first-party file bytes matched SHA-256 manifest entries on apex and www (5/5).
- [x] `/healthz` returned HTTP 200 `ok` on apex and www.
- [ ] Native deployment receipt from the existing VPS2 Coolify application.
- [ ] Evidence that the ordinary GitHub App main-push webhook reaches/deploys the existing VPS2 resource without manual intervention.
- [ ] Real-device/mobile and screen-reader acceptance.
- [ ] Image-rights confirmation.
- [ ] Functional mail send/receive test (not attempted).
- [ ] Separate operator/supplier/legal/privacy/tenant acceptance before any commercial booking, payment or personal-data flow.

The 2026-12-10 session could not fetch raw release/health endpoints through its web tool; that tool limitation does not negate the 2026-12-09 audit and is not a new live probe. Main Coolify run 47666432738 had a live-gate failure during the earlier stale-SHA window even though its production-container job passed; Pages run 47666432802 passed. Preserve issue #19 as open until native deployment/webhook evidence is recorded. No new main push or production configuration change is authorized to force this proof.

---
