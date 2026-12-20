## 2026-12-05 — Canonical LIVE host verification (not the generated diagnostic URL)

READ-ONLY CI [run 47606958826](https://github.com/takatakca/CUBARESORT.CA/actions/runs/47606958826) verified `03d4a28210df45594fdd9fe4245e65d19a2fd956` with the **entire** release asset SHA-256 manifest on BOTH `https://cubaresort.ca/` and `https://www.cubaresort.ca/`, with mail-safe public DNS PASS. Generated `sslip.io` returned HTTP 418 for release.json while public hosts passed. GitHub Pages exact-SHA fallback run 47606688128 attempt 2 passed.

The selected production is **apex/www LIVE**, not the diagnostic hostname. The proposed PR #16 policy fix makes both production hosts and mail-safe DNS MANDATORY when `CUBARESORT_COOLIFY_PRODUCTION_READY=true`; the generated hostname is still checked and reported but its route-specific failure cannot override verified canonical production. Before production-ready, the configured diagnostic host remains mandatory. Do not remove any full SHA/digest checks or infer native webhook delivery solely from a public release SHA.

No purchases, external contact, mail test, DNS/MX changes or new deployments are authorized beyond reviewed, non-destructive GitHub LIVE code releases. Current branch change has not yet been merged; after merge demand fresh main-push CI, complete manifest on apex/www, and Pages fallback. Confirm VPS2 native deployment mechanism separately.

## LIVE-only release policy and December 5 evidence

Main `03d4a28210df45594fdd9fe4245e65d19a2fd956` is a reviewed CSP stylesheet-only release. Require the new main's native VPS2 Coolify receipt and exact public SHA/full-manifest proofs before declaring production updated. A separate signed December 5 Drive check recorded **951093b7** at apex/www/Pages with 33/33 hashes; the earlier 43635009821 failure was HTTP 418 only on the generated sslip host. The December 5 note does not certify the later CSP merge. Keep both receipts rather than treating either as nonexistent.

Matt must individually authorize any purchase or external communication/delivery. Do not send test mail, supplier inquiries or production transactions. Work only with the existing LIVE application and approved repository; no replacement Coolify instance, DNS changes or staging-to-production shortcut.

## 2026-12-05 — Current release discrepancy and safe diagnostics

`main` is `951093b7e69c76280f384d6aabbb27a0497594ed`. Pages run 43635009894 passed, while production Docker validation passed but Contabo live job 43635009821 failed: the generated HTTPS hostname repeatedly returned HTTP 418 for `release.json`. Do **not** infer a current production SHA or attempt a new main release just to trigger a webhook. The earlier 2026-11-07 native VPS2 recovery proved only the older baseline; future automatic main pushes still need actual native deployment evidence.

On review branch `ops/coolify-live-diagnostics-20261205`, a failure-only diagnostic step in the existing Coolify CI workflow tests generated host, apex and www independently with the **same expected full SHA and complete content digests**. The original verifier still fails the workflow; the diagnostic cannot waive, change or deploy the release. No credentials, DNS, MX, hostname routing or Coolify resource changes are performed.

**Operator-dependent next action:** confirm access to the existing **VPS2** Coolify controller/application, inspect its deployment/webhook health and target, deploy the **unchanged current** main SHA through the authorized existing resource, then rerun the failed exact-live job only when the actual release is observed. Preserve the separate MochaHost mail routing and keep real send/receive acceptance separate.


# Current deployment checkpoint — 2026-11-07

Signed: Codex — ChatGPT Work. The Nov4 stale-release incident is resolved for baseline `060b7882f25a3525e7f57a8ca750031e2be1c831`: native VPS2 deployment `duwtogihfcb3l5yupbzqmgth` finished 07:45:17 UTC; full-manifest HTTPS and mail-safe DNS verification passed. Container/live run 42313629328 (attempt 2) and Pages run 42313629132 passed.

Use the existing application `ci7ltew4v50e4fwq63tfvtg6` on the **separate VPS2 Coolify controller**. The recovery was operator-triggered. Reconcile the original GitHub App webhook destination with the two controllers before claiming future automatic deployment; do not recreate the application. Preserve Dockerfile.coolify, port8080, DNS and independent mail. Every later main SHA, including documentation merges, needs its own CI/native deployment/full-manifest receipt in [issue #10](https://github.com/takatakca/CUBARESORT.CA/issues/10).

The Nov4 gate on PR #12 is satisfied. Older operational snapshots below are historical; their automated-release claims apply only to their dated evidence. Mail delivery remains untested.

---

# Deployment operations — CUBARESORT.CA

Updated 2026-11-04. Production hosting remains the separate Coolify application on Contabo; the latest main release is **not yet verified live**.

## Current-main deployment checkpoint — 2026-11-04

- Main: 7e6a63cee07d20932c33db3fb5b2d33fae4108a2.
- Pages/Node 22 validation run 41808241223 succeeded.
- Coolify/container run 41808241176: actual production image, health, release-integrity and private-path checks passed; generated-host external HTTPS exact-SHA verification failed because the endpoint served another release.
- Do not claim current-main deployment on the generated host, apex or www. The Pages fallback is current; the custom-domain production release is not verified.
- No retry, new deployment, DNS/mail edit or credential action was performed. Connected Coolify access showed a sign-in screen; use only an owner-authorized access path.
- Once the unchanged SHA is deployed, verify the full SHA and every entry in the expanded release.json manifest on generated host, apex and www, as well as DNS/MX separation. Then retry only the failed live job.

Updated 2026-10-16. Production hosting is the separate Coolify application on Contabo.

## Proposed editorial guide deployment (branch-only as of 2026-10-16)

- New distinct FR/EN/ES static guide pages are generated at `guides/{fr,en,es}/cuba.html`, linked from the homepage and indexed in `sitemap.xml`. Guide pages use relative first-party assets/navigation so the Pages fallback path also works. No backend, account system, live booking or AI has been activated.
- The generated pages and `assets/guide.css` / `assets/guide.js` are included alongside the original nine integrity files. A future merge must prove all **14** SHA-256 manifest digests and the full current GitHub main SHA at generated Contabo HTTPS, apex, www and Pages; the public DNS/MX separation preflight remains mandatory. Production main is untouched until PR approval.
- The master TAKATAK V1 SSO, approved operators, rights-cleared media and 5% price-match terms are separate activation gates; do not invent secrets or modify Coolify webhook/domain/DNS/mail. Real mailbox delivery is still untested.

## Verified automatic production release — 2026-10-16

Main `d64603349ed7c967590c41b7e2005cab391142de` automatically deployed through native Coolify Webhook `5yufbgsdz9bccmoe9h15vnzc` on 2026-10-16. Production container/live [run 38921978874](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38921978874) and Pages [run 38921978877](https://github.com/takatakca/CUBARESORT.CA/actions/runs/38921978877) both passed. The live job explicitly reports `PRODUCTION_READY: true`, public DNS/mail separation, and full SHA plus all nine file digests on both apex and www.

The hosting incident is resolved. Later evidence-only main commits require their own normal automatic verification; the final current SHA/run/deployment is recorded in issue #1. Functional mail delivery is still untested. Earlier instructions to merge PR #6 or finish its acceptance describe the completed checkpoint.

## Production settings

| Setting | Value |
| --- | --- |
| Production | https://cubaresort.ca/ and https://www.cubaresort.ca/ |
| Contabo IPv4 | 31.220.96.134 |
| Coolify project / environment | CUBARESORT / production |
| Resource UUID | ci7ltew4v50e4fwq63tfvtg6 |
| Repository / branch | takatakca/CUBARESORT.CA / main |
| Deployment | Existing authorized GitHub App, Deploy on push (webhooks) |
| Builder / path / base | Dockerfile / /Dockerfile.coolify / / |
| Internal port | 8080, no host port mappings |
| Source commit | Available during build; explicit Dockerfile build arguments |
| Readiness | Dockerfile healthcheck: release identity, static files and /healthz |
| HTTPS | Valid certificates for apex/www; HTTP redirects to HTTPS |
| Production acceptance variable | CUBARESORT_COOLIFY_PRODUCTION_READY=true |
| Generated HTTPS diagnostic URL | https://ci7ltew4v50e4fwq63tfvtg6.31.220.96.134.sslip.io/ |
| Pages fallback | https://takatakca.github.io/CUBARESORT.CA/ |

Coolify resource: https://coolify.takatak.ca/project/ayhntlw7pcxy46nqiubhrnp5/environment/bkqnnzcbjc8q2lcxndyenjpl/application/ci7ltew4v50e4fwq63tfvtg6

Main pushes automatically create a native Coolify webhook deployment. No new deployment token or permissions are needed. `Dockerfile.coolify` runs the Node 22 checks, tests and build and validates the final unprivileged Nginx image before replacement. `.github/workflows/coolify.yml` independently exercises the actual container, private-path isolation and runtime integrity, then verifies the exact current-main HTTPS release and every first-party SHA-256 entry in the current `release.json` manifest. The manifest has expanded beyond the original nine-file set; never hard-code the historical count. With production readiness enabled it also requires mail-safe public DNS and exact apex/www releases. The whole group retries during rolling replacement; a newer main prevents a stale-release claim.

The portal has no server database or uploaded content; Git is the content source. No persistent volume is required. Browser-local favourites remain local. Keep the separate application, existing healthcheck and shared-server build limit intact.

## Accepted domain repair

The owner repaired provider DNS publication on 2026-10-16. The reported HTTP 404 was then traced to pending Coolify domain configuration. Deployment `1ckyac9swtil2zrjjhezhrcb` applied it and became healthy at 15:06:16 UTC. Independent checks passed on apex and www for full main SHA `ff907675207f32f0d113f07f01a1d7d11c97ed0e`, all nine asset digests, `/healthz=ok`, valid HTTPS and HTTP redirects. This is the initial routing acceptance, not a substitute for verifying the subsequent automatic operations-merge release. Record that release's actual SHA, native Webhook deployment and Actions links in issue #1.

## DNS and mail preservation

The existing 25-record zone and four nameservers were exported before changes. Apex A is `31.220.96.134`; www remains an apex CNAME; no web AAAA is approved. Mail stays independent: MX `0 mail.cubaresort.ca`, mail A `209.42.24.127`, Local Mail Exchanger. SPF, DKIM, DMARC and service routes remain on their documented MochaHost destinations. Existing nameservers were retained.

`npm run check:domain-dns` is read-only and rejects wrong apex/www hosts, unexpected IPv6, apex-following MX and mail pointing at the web server. It does not prove mail delivery. No send/receive test has been performed or email sent. See `docs/DOMAIN_CUTOVER_20261016.md` for exact records, backups and limitations. Historical missing-zone/REFUSED blockers and the unsubmitted support draft are superseded.

## Release verification

Use Node 22 in CI. Run `npm run validate` and `GITHUB_SHA=FULL_SHA npm run build` before release. After a main push, inspect both current-main Actions workflows and the native Coolify **Webhook** deployment. Then run:

```sh
npm run check:domain-dns
npm run verify:live -- --url https://cubaresort.ca/ --sha FULL_40_CHARACTER_MAIN_SHA
npm run verify:live -- --url https://www.cubaresort.ca/ --sha FULL_40_CHARACTER_MAIN_SHA
```

Require `/healthz` HTTP 200 and both HTTP-to-HTTPS redirects. Never disable TLS validation or accept metadata without fetched asset checksums. The executor may use public DoH through the guard's injected lookup when direct DNS sockets are unavailable; CI must still run the ordinary real-DNS guard.

## Pages fallback and rollback

Settings → Pages uses GitHub Actions, with no custom domain. `.github/workflows/publish.yml` validates PRs and publishes main only after successful checks, then verifies exact HTTPS SHA and file bytes at the Pages project path. Keep this fallback active.

For an application regression, revert with a normal tested main commit or use this application's known healthy Coolify image; reverify exact release/health. Do not reset unrelated branches or change other server resources. DNS rollback restores the exported records, preserving independent mail; never guess original values or replace nameservers. The confirmed bolonca root archive is `/home/bolonca/migration-backups/cubaresort-20261016/site-before-cutover.tar.gz`; this is not a backup of the older inaccessible 209.42.24.125 installation. Merely restoring old web DNS may restore the former broken site, so test before any rollback.

PR #3's Next.js proposal, supplier integrations, lead collection and payments remain separate from hosting operations.

## Historical release evidence from PR #21 · December 2026

The entries below describe the releases checked on their respective dates. The December 11 result for `4e55e5b7` does not certify the December 20 main revision `a7b5a13ad83e25029411e2aa09cc4c4165f657d5`. Keep #21 in draft until the VPS2 deployment receipt and normal GitHub webhook delivery are verified for the same application. Track both in [issue #10](https://github.com/takatakca/CUBARESORT.CA/issues/10).

### 2026-12-11 follow-up — read-only canonical production verification

Workflow [48802268295](https://github.com/takatakca/CUBARESORT.CA/actions/runs/48802268295), read-only diagnostic job [150043481437](https://github.com/takatakca/CUBARESORT.CA/actions/runs/48802268295/job/150043481437), determined expected main by querying the current Git ref. Expected SHA: `4e55e5b783846add0e85e389787d6c9e799576da`.

Results:
- `npm run check:domain-dns`: PASS — public web DNS targets `31.220.96.134`; mail uses separate hostnames.
- `https://cubaresort.ca/`: PASS — exact current main SHA, expected homepage/application/stylesheet/hotel directory, and SHA-256 integrity for all current release assets.
- `https://www.cubaresort.ca/`: PASS — exact same current main SHA and all current release-asset hashes.
- Generated Contabo sslip.io diagnostic URL: `release.json` HTTP 418. This is a distinct diagnostic hostname; it does not invalidate the independent apex and www passes.
- The workflow's required main-push exact-live job was skipped because this was a PR event. This run did not deploy or change production.
- Node22 static test/build run [48802267575](https://github.com/takatakca/CUBARESORT.CA/actions/runs/48802267575) and the overall production-container/read-only diagnostic workflow [48802268295](https://github.com/takatakca/CUBARESORT.CA/actions/runs/48802268295) completed success.

**Still not proven:** native deployment receipt from the existing VPS2 Coolify application and normal GitHub App webhook delivery to that same resource. Keep issue #19 open until both exist. This read-only public result verifies the sites are now serving current main; it does not prove which controller delivered that revision or that future automatic pushes work.

The latest Pages exact-SHA evidence remains the owner-recorded Dec9 audit; this Dec11 job did not probe Pages or `/healthz`. Actual mail delivery remains untested.

---

### 2026-12-11 — Production receipt and preview distinction

Direct GitHub fetch confirms `main` remains `4e55e5b783846add0e85e389787d6c9e799576da` (main commit dated 2026-12-06 15:21:35 UTC).

Latest usable canonical production evidence remains the owner-recorded issue #19 audit from 2026-12-09 09:39 EST: apex/www/Pages reported the same current SHA; manifest 34/34 matched; sampled first-party SHA-256 5/5 matched; `/healthz` returned HTTP 200 `ok` on apex/www. This session reattempted direct reads of apex/www release.json and health endpoints on 2026-12-11; the web tool returned them inaccessible. No fresh production pass is claimed.

PR #21's Vercel GitHub status returned `success` / deployment completed on 2026-12-10 22:50:20 UTC, with a **PR preview** at `https://cubaresort-ca-git-docs-rotation-362029-takatakcas-projects.vercel.app` (the authoritative URL is also recorded in the PR bot comment). It is not the Coolify production resource, not apex/www, and not a native VPS2 deployment receipt. It does not close issue #19 or establish normal GitHub App webhook delivery.

Issue #19 remains open pending:
- Native deployment receipt from the existing Coolify VPS2 application for current main.
- Evidence that the ordinary GitHub App main-push webhook reaches/deploys that same existing resource.
- Post-receipt exact full-SHA and every-current-manifest verification on apex and www, public mail-safe DNS, and `/healthz`.

Do not create another application, change DNS/MX, expose secrets, deploy manually without owner-authorized existing-controller access, or push main simply to trigger a webhook. Current branch metadata also reports main unprotected/required checks off; review as a separate owner/admin decision before modifying governance settings.

Google Drive handoff was not updated: connector is disabled by admin in the available integration registry and browser context is unavailable. GitHub docs are updated separately.

---

### 2026-12-10 — Latest public release evidence and remaining controller proof

Latest owner-recorded independent read-only audit (issue #19; 2026-12-09 09:39 EST) reports current main `4e55e5b783846add0e85e389787d6c9e799576da` at apex, www and Pages; 34/34 manifest entries matched; sampled first-party files matched 5/5; `/healthz` returned HTTP 200 `ok` on both canonical domains.

Main's 2026-12-06 Coolify run [47666432738](https://github.com/takatakca/CUBARESORT.CA/actions/runs/47666432738) passed the production container job but failed the exact-live job while apex/www served older `dcbed81`. The owner-recorded 2026-12-09 audit reports that public mismatch later reconciled. Pages run [47666432802](https://github.com/takatakca/CUBARESORT.CA/actions/runs/47666432802) succeeded.

**Not certified:** native VPS2 Coolify deployment receipt and routine GitHub App webhook delivery. Issue #19 remains open until both are evidenced. A web-tool fetch of the raw release/health endpoints on 2026-12-10 was refused; do not interpret that as an outage or as refreshed verification.

Keep the existing application/resource, webhook, DNS and independent mail records unchanged. Do not push/merge main just to provoke deployment. Require owner-authorized access to the existing VPS2 controller and record its native deployment ID/commit before closing the incident.

---
