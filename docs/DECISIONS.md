## 2026-12-05 — Required LIVE hosts versus optional diagnostic hostname

- Decision grounded in the READ-ONLY PR #16 [run 47606958826](https://github.com/takatakca/CUBARESORT.CA/actions/runs/47606958826): both canonical public LIVE hosts served the exact new main `03d4a28210df45594fdd9fe4245e65d19a2fd956`, all manifest digests and DNS/mail separation, while the generated sslip.io host returned HTTP 418. The previous workflow mistakenly failed before testing either real public domain.
- Production acceptance with CUBARESORT_COOLIFY_PRODUCTION_READY=true must require complete exact-SHA/digest validation on **both** apex and www plus public mail-safe DNS. The generated technical route is read-only/non-gating diagnostic. Before custom-domain activation, the configured host remains required; release acceptance never relies on metadata alone.
- This does **not** certify native GitHub App webhook delivery to the existing VPS2 Coolify controller. Prove the deployment receipt separately. No third-party outbound communications, transactions, purchases or personal-data collection without Matt's per-item approval; LIVE only.

## Release decision — 2026-11-07

Signed: Codex — ChatGPT Work. Preserve the current static premium FR/EN/ES application and all source history. Integrate documentation PR #9/#12 after reconciling their dated claims with the verified Nov7 recovery; the owner authorized sequential reviewed merges and existing deployments. Keep full current-manifest verification (not a fixed historical nine-file count), independent mail and the existing VPS2 application. Future automatic webhook delivery needs its own evidence.

Do not merge the old Next.js conversion (#3/#5) as a deployment repair; current premium, notebook, security, cache-versioning and release-integrity parity must be demonstrated first. Draft #7/#8 source research must be reconciled selectively with the already-delivered premium implementation, without restoring their older application/build files. [Current evidence and remaining work](AGENT_HANDOFF.md).

Older decisions below remain historical context; commercial/provider dependencies are unchanged.

---

# Architecture and release decisions — CUBARESORT.CA

Updated 2026-10-16.

| Decision | Rationale / limit |
|---|---|
| Continue the current static FR/EN/ES portal on `main` | It is working code with successful GitHub Pages releases. A from-scratch rebuild would discard features and increase release risk. |
| Treat the property list as a directory, not inventory | 169 names across 13 regions include unconfirmed archival records. There are no trustworthy per-property rates, rooms, reviews or live availability. |
| Do not merge PR #3 as part of DNS/Pages repair | Its Next.js/Supabase architecture is separately proposed and not at feature parity or commercially approved. It also raises new authorization requirements. |
| Use a separate Coolify application on Contabo for the informational site, retaining Pages as fallback | Owner explicitly requested Contabo and automatic GitHub deployment on 2026-10-15. Preserve the existing static product and checksum verification. Confirm real deployment and DNS acceptance before claiming production cutover. |
| Stamp `release.json` with SHA-256 of first-party files | SHA-only metadata can coexist with stale or mismatched assets; hashing the generated output and checking fetched bytes makes a mixed deployment fail CI. |
| Reject unsafe custom-domain DNS when production-ready validation is enabled | Public read-only preflight must confirm apex/www web target and a separate resolving MX target; still require original-zone export and actual mail acceptance before any change. |
| Keep production on Contabo and mail independently on MochaHost | Existing-zone access and backup became available in bolonca; the owner repaired public DNS. On 2026-10-16 apex/www TLS and exact release acceptance passed after pending Coolify routing was applied. MX now targets mail.cubaresort.ca at 209.42.24.127. Preserve all original backups and nameservers; mail delivery remains untested. |
| No backend lead collection, payment or booking without a provider | No verified recipient, approved travel operator, supplier agreements, consent processing or tenant-scoped permissions exist. Draft-only interactions avoid misleading transactions. |
| GROUPE TAKATAK retains master identity/data authority | If integration is approved later, use authenticated server-side, tenant-scoped APIs; no duplicate master CRM or credentials in browser code. |

Re-evaluate a decision only with new, verifiable evidence; update this record and the handoff in the same changeset.

## 2026-10-16 — Evidence-first resort microsite expansion

- Continue the existing static portal and its 169-property IDs, including 34 archival/unconfirmed entries. In phase one, use `?hotel=<id>` links for distinct localized informational profile views, not an unapproved Next.js migration or commercial booking implementation.
- Keep third-party facts and dates in `assets/resort-profiles.js` with explicit source links; never imply that distributor-reported hotel features establish a current supplier agreement. Unknown beach frontage is represented as null. No third-party images, verbatim user reviews, ratings or pricing without appropriate rights and current authorization.
- Include the new profiles module in the SHA-256 manifest. Preserve validation of the nine established first-party assets. Any new main merge still needs actual container, DNS/mail separation and exact SHA plus all manifest digests at all production hostnames and Pages. Functional mailbox acceptance has not been established.
## 2026-10-16 — Curated multilingual travel guide and controlled partner roadmap

- Preserve current Contabo static site and existing main. Add separate crawlable guides for FR/EN/ES with helpful original summaries, official visa/advisory/UNESCO links, unique metadata and human-confirmed sources; reject automatically generated thin or duplicative SEO pages. Google position #1 is not guaranteed.
- Professional travel-agency aesthetics do not establish legal travel-agent status. No real booking, lead capture, public 5% price-matching promise or live partner registration while commercial authority in issue #2 remains unresolved.
- TAKATAK V1 stays master for identity/tenant/permissions. CUBARESORT will require a distinct server-side, tenant-scoped partner content service and reviewer moderation; no shadow identities, API tokens or prices in static files. AI may draft but may never bypass human review.
- Add the three guide pages, stylesheet and interaction module to the checksum manifest (14 total) and use full built release validation before public launch. Keep FR/EN/ES and existing Pages fallback intact.

