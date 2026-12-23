# Kennel Registry

[![Source](https://img.shields.io/badge/source-main-black)](https://github.com/kujolang/kennel-registry)
[![built for Kujo](https://img.shields.io/badge/built%20for-Kujo-white.svg)](https://github.com/kujolang/kujo)

Generated distribution of official Kujo package releases at https://kennel.kujolang.ai. GitHub remains the development platform. This is not a repository mirror.

`registry/` is the direct Cloudflare Pages output directory. No application server, database, Worker or object store. `official-packages.json` explicitly enrolls reviewed packages using repository names and immutable GitHub IDs. Unscoped names belong to Kujo.

## Read contracts

* `/api/v1/index.json`: small discovery summaries.
* `/api/v1/packages/<name>.json`: versions and latest stable.
* `/api/v1/packages/<name>/<version>.json`: exact release manifest.
* `/packages/<name>/<version>/{package.tar.gz,manifest.json,checksums.txt,provenance.json}`.
* `/<name>` and `/<name>/<version>`: human pages; `/<name>.md`: agent overview.

Future identities use `@scope/name` in these routes. Metadata already distinguishes scope, owner type/ID and official status. Accounts and third-party publishing are unavailable. Dynamic publishing/storage may replace Git-backed writes without changing read URLs or lock semantics.

## Publishing and backfill

The central implementation lives in `kujolang/kennel/scripts/registry` and `.github/workflows/publish-kennel-package.yml`. Only published GitHub Releases qualify. Tag pushes do not publish packages. The registry requests reconciliation every 15 minutes (GitHub may delay scheduled runs) and supports manual `releases.yml` dispatch with optional package and existing release ID. Both use the same builder; no test releases are created.

The workflow fetches the exact tag commit, verifies enrollment/version, packages tracked Git blobs using Kujo include/exclude controls, normalizes USTAR+gzip, computes digests, records release/workflow provenance, validates the registry and publishes one atomic Git commit. Pages Git integration deploys that commit. A final check waits for production discovery and verifies archive digests.

Changebucket v1.0.0 was historically named ChangeBudget. Its exact release has `kujo.toml`, not `kennel.toml`. A commit-pinned policy permits a generated distribution manifest; provenance records its digest and original identity. Released code remains unchanged. The CLI is `changebudget.kujo`; this release did not declare a license.

## Immutability and recovery

Never casually edit published version directories or exact version JSON. Same version/different archive or source is rejected. Identical retries preserve the first complete publication and its provenance. Regenerate mutable discovery/human pages with the central generator. Restore damaged immutable files from the last verified Git commit, review digests/release IDs and push one recovery commit. Do not silently rebuild or replace history.

Enrollment requires reviewing suitability as a public reusable Kujo package, obtaining its repository ID, adding an explicit policy entry and verifying a real release. Do not enroll websites, infrastructure, experiments or all organization repositories automatically.

## Deployment and trust

Pages production branch: `main`; build command: none; output: `registry`; domain: `kennel.kujolang.ai`. `_headers` and `404.html` are source controlled. No SPA fallback or expanded source deployment. Current limits: archive 8 MiB, expanded USTAR 64 MiB, 10,000 files. Stable URLs permit future object storage if actual limits require it.

Provenance statements bind archive/release identity through the trusted HTTPS registry. They are not independent cryptographic signatures. Registry write access and publishing automation remain the trust root. Clients verify archive and provenance digests before staging and replacement.

Production activated 2026-09-08. The Git-connected Pages project is `kennel-registry`; the verified deployment settings are recorded in `cloudflare-pages.json`. DNS and TLS are active for `kennel.kujolang.ai`. Kennel 1.1.0 requires the published Kujo 1.4.0 runtime or newer; historical Kennel package releases retain their original client behavior. No historical release was rewritten to include new registry support.

## Ecosystem coverage

The registry contains 45 public Kujo packages. See [ENROLLMENT.md](ENROLLMENT.md) for current versions and release adaptations, and [release-audit.json](release-audit.json) for the September 25 review of all 100 organization repositories, including reviewed Git dependencies and other installation surfaces. [catalog.json](catalog.json) holds reviewed discovery copy; immutable release metadata stays unchanged.

The [AI SDK package page](https://kennel.kujolang.ai/ai-sdk/) links to the [common provider setup guide](https://docs.kujolang.ai/ecosystem/providers/#configure-a-provider). That guide pins the newer AI SDK source separately from the published package. A reviewed `documentation_url` in the catalog is rendered on the unversioned package page.

Dispatch, Anthropic, and Ollama require Git for their exact AI SDK dependency. Kennel locks the reviewed commit; a separate registry release of that dependency is not required. See ENROLLMENT.md for the source-identity checks and acceptance evidence.

## OpenCode integration

[Kujo OpenCode](https://docs.kujolang.ai/tools/kujo-opencode/) uses npm and
OpenCode 2, not a Kennel package. Install `@kujolang/kujo-opencode@0.2.1` with npm,
then run `kujo-opencode setup` in your project. Its reviewed external-install
classification is recorded in [ENROLLMENT.md](ENROLLMENT.md).

## Native installer and release activation

The native publisher provides `/getting-started/`, an inspectable `/install.kujo`, and a checksum-pinned `/install.sh`. These are generated by the pinned Kujo-native Kennel publisher; do not hand-edit them. The site retains a preview notice until the latest stable Kennel archive contains installer protocol 2. Historical package artifacts and exact version metadata are unchanged.

Public bootstrap requires Kujo 1.4.0 or newer, followed by Kennel 1.1.0 or newer. Kujo 1.4.0 supplies the isolated imports, locking and process/filesystem operations required by the native installer. Python is no longer a consumer or publishing prerequisite. The pinned workflow installs its checksum-verified exact Kujo runtime; Git and the GitHub CLI remain publishing tools. Reconciliation consumes actual published releases; it never creates them. Review the companion Kennel `docs/registry/release-candidate.md` for release verification.

To regenerate mutable pages using a compatible runtime, set `KUJO_BIN` to its absolute path and `KUJO_MODULE_PATH` to the Kennel checkout, then run `"$KUJO_BIN" run "$KUJO_MODULE_PATH/scripts/registry/generate_registry.kujo" --isolated-imports -- /absolute/kennel-registry/registry`. The native builder records `kennel-kujo-ustar-gzip-v1`; existing releases retain their original archive bytes and builder provenance.

Users install Kennel once, then use `kennel add NAME` for project dependencies or `kennel tool install NAME` for global commands. `kennel tool update` refreshes installed unpinned tools; `kennel self update` updates the client. The scheduled official-release reconciliation and Pages Git deployment keep new package releases available without changing those commands.

If a reconciliation fails, inspect its failing step before retrying. Transient GitHub read failures receive four bounded attempts; authorization errors and malformed JSON fail immediately. Dispatch `releases.yml` for the affected package and existing release ID to recover. Cancel a stale queued run only after confirming it has no assigned runner, then dispatch a fresh run. Successful publication ends with live Pages metadata and archive verification.

## Kennel 1.1.0 activation

Published GitHub Release ID: `388030178`; exact source commit: `093d44dddcebebd99bd8987e3efcb7e044dc45a7`. The native client is live and the preview notice is removed. Archive SHA-256: `d20d585c4b1edc00718726f8f286712a64413f3c5d952a4be05976de318a3299`. Independent release and registry builds agree.

The public shell downloader writes verified bytes, and the standalone native bootstrap preserves module import boundaries in a private temporary directory. Those mutable delivery fixes did not alter the published package. [macOS/Linux public acceptance](https://github.com/kujolang/kennel/actions/runs/34782478651) verifies installation and updates against the actual production registry.

## Historical Kujo 1.6 runtime guidance

The earlier homepage and getting-started refresh identified published Kujo 1.6.0 native and npm artifacts across five runtime targets. Kennel 1.1.0 still requires Kujo 1.4.0 or newer, and its native bootstrap remains macOS/Linux only. Runtime releases do not rewrite registry package versions or stabilize experimental participant SDKs. Mutable pages were regenerated with the pinned central publisher; immutable version metadata and archives are unchanged.

## Runtime guidance and snapshot verification

The landing and getting-started pages link to the
[Kujo installation guide](https://docs.kujolang.ai/install/) for the current
consumer runtime. Kennel still requires Kujo 1.4.0 or newer. The reconciliation
workflow and the read-only snapshot check use a checksum-verified Kujo 1.11.0
publisher runtime and a reviewed publisher source commit.

Regenerate the mutable files from the repository root with an isolated
checkout of that publisher:

```bash
KUJO_MODULE_PATH=/absolute/path/to/kennel \
  kujo run /absolute/path/to/kennel/scripts/registry/generate_registry.kujo \
  --interpreter --isolated-imports -- registry
git diff --exit-code -- registry
```

The generator audits archive, provenance and exact version metadata before
writing the projections. The snapshot workflow repeats this verification on
pull requests and pushes. When promoting a publisher, update both the
reconciliation workflow's reusable pin and the snapshot workflow's matching
source pin.

## Kujo Hermes 0.1.0 — external installation

Reviewed November 10, 2026: [Kujo Hermes](https://docs.kujolang.ai/tools/kujo-hermes/) is a native Hermes Python plugin, not a reusable Kujo package. Install with `hermes plugins install kujolang/kujo-hermes`, then run `hermes kujo setup --trust-workspace .` with Hermes, Git and Kujo already installed. [Official release](https://github.com/kujolang/kujo-hermes/releases/tag/v0.1.0). No Kennel enrollment, archive or immutable version record is created.
