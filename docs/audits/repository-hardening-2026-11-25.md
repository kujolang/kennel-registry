# Kennel Registry hardening

## Repository

- Repository `kujolang/kennel-registry`, branch `main`
- Starting commit `09fee0477c43c0133e2b5b235c37a2d58d2e5cb3`
- Verified implementation `ba1f2a8ec742e96ff87a6862d2eb46d3c6709176`
- Static Cloudflare Pages distribution for 45 enrolled Kujo packages. The scheduled workflow calls the central Kennel publisher. The registry publishes exact release archives, manifests and provenance alongside reproducible discovery and human pages.

## Findings

| ID | Priority | Area | Evidence and action | Status |
| --- | --- | --- | --- | --- |
| KR-01 | P1 | Local generation | The documented bare `registry` output path resolved `catalog.json` from the filesystem root. A baseline regeneration drifted in 18 files and lost five reviewed descriptions. Normalize the publisher output root before loading the catalog. | Fixed |
| KR-02 | P1 | Onboarding provenance | The Software Factory section existed only in generated onboarding output. The previous generator removed it. The reviewed section now lives in the central template. | Fixed |
| KR-03 | P2 | Runtime guidance | Landing and onboarding pages duplicated an obsolete current-runtime recommendation. Both now point to the canonical Kujo installation guide. The publisher runtime and consumer minimum keep their separate roles. | Fixed |
| KR-04 | P1 | Snapshot verification | The Git-connected Pages output could drift from the reviewed publisher source. A read-only workflow validates immutable artifacts and requires byte-identical regeneration of the tracked snapshot. | Fixed |
| KR-05 | P2 | Deployment verification | The publisher compared discovery metadata alone and re-fetched earlier verified archives if a later request failed. The verifier checks landing, onboarding and sitemap, then retains successful archive checks across retries within the same run. | Fixed |

## Scope and compatibility

| Phases | Evidence |
| --- | --- |
| 0–2 | Reviewed registry layout, enrollment and policy, static API and directory URLs, publisher scheduling and provenance, historical artifact rules, and Cloudflare Pages configuration. Regenerated the baseline with the reviewed central code. |
| 3–4 | The verifier now keeps one digest per verified archive URL in a single run. Archive and metadata read ceilings remain enforced. Site generation uses tracked archives as read-only inputs. No latency or memory saving is claimed. |
| 5–6, 15 | Checked compact discovery and public Markdown summaries. Discovery remained byte-identical at 13,030 bytes. The repo publishes static evidence and performs no model, replay, or tool-registration call. |
| 7–9 | Verified the trust chain from enrollment and tagged source through archive digest, exact metadata, provenance, Git commit and HTTPS Pages artifacts. The CI snapshot job has read-only repository access. |
| 10–11 | Preserved API and immutable package paths, schema, enrollment, release identity, provenance and hosting config. Updated the two publisher pins together. |
| 12–13 | Snapshot CI uses the central generator's existing archive and provenance checks and detects tracked or untracked generated changes. The deployed check accounts for observed Cloudflare email-protection comment removal. |
| 14–16 | Updated source and maintainer guidance. Preserved historical SEO evidence, all enrolled packages, immutable files and exact version API documents. |
| 17–18 | See the evidence below. |

## Verification

- With the previous generator, `kujo run scripts/registry/generate_registry.kujo --interpreter --isolated-imports -- registry` changed 18 files, including the omitted Software Factory section.
- The corrected generator passed for 45 packages and checked 117 archives, matching provenance, checksums and exact version metadata. Local Kujo 1.9.0 and 1.10.0 produced identical registry patches. Only the landing and onboarding pages changed.
- Staged the two pages, regenerated from the checkout root, and verified `git diff --exit-code -- registry`, an empty untracked registry listing, and `git diff --cached --check`.
- The revised `scripts/registry/verify_deployment.kujo` passed a live read against the prior tracked snapshot, including all 117 archive digests and the four mutable routes. The publisher and snapshot workflow retain their pinned Kujo 1.8.2 release runtime.

## Cross-repository provenance

The canonical producer is `kujolang/kennel@71cbfd08abf2725d4df17fdfea3c7b6eeb836cd3`. Reconciliation calls its pinned workflow wrapper at `7c76eaee1791a5b618fa29df940398a1e9c32cbe`.
