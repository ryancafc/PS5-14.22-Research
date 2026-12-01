# PS5 14.22 Research — Phase 27B

Date: 1 December 2026
Disposition: PASS WITH QUALIFICATIONS (documentary and integrity audit only).

## Scope and methods
Reopened the Phase 26D ZIP and original conversation screenshots, Phase 27A report and supplied desktop regression JSON. Used a fresh SHA-256 and ZIP CRC check, image decoding, visual inspection of captures and redactions, and reconciliation of JSON test records against comparison summaries. This is a separate audit pass, not independent third-party replication or a new experiment.

## Integrity findings
- ZIP CRC check passed; 17/17 listed entries matched SHA-256. The only unlisted ZIP member is the manifest itself, as expected.
- 14/14 original screenshots match the inventory hashes and byte lengths; 14 distinct digests and 14/14 dimensions 1280 x 720.
- 14/14 bundled screenshot hashes match the inventory. Twelve are original-byte copies and two are redacted derivatives. Both derivatives were visually inspected; identifying information is covered and relevant observations remain visible. This is not a guarantee against all metadata or provenance disclosures.
- JSON contains 64 distinct browser/run/test triples, all pass. All 16 comparison records match the underlying records; both browser fixture-hash dictionaries match the top-level dictionary. Actual fixture bytes and raw logs were not provided. No browser experiment was rerun.

## Claims and qualifications
See CLAIM-AUDIT.csv for 23 selected claims. Counts: Supported: 13, Unresolved: 3, Supported with qualification: 5, Not established: 1, Historical scope clarified: 1.

Firmware 14.22 and both automatic update switches off are visually supported. Physical model remains operator-supplied. The public benchmark scores 338/555 and 363/588 are correctly transcribed but use different test sets. No security or performance ranking follows. Three benchmark-reported differences, one partial overlap, twelve unmatched cases and zero matched-fixture comparisons are supported by the documentary record. The original Phase 26D statement about missing desktop results was scoped to that phase and is now superseded by the supplied JSON; no change to historical files is needed.

## Outstanding gaps and disposition
- Exact benchmark revision, raw capture provenance, physical console model and official guide access remain unverified.
- Historical raw logs, missing Phase 20/21 records and original local deliverables remain unresolved.
- Source-to-retail binary mapping and independent retail reproduction remain unverified. No new vulnerability or working jailbreak has been established.
- Preserve original private screenshots locally. Publish only redacted derivatives after maintainer review. The audit is not proof of authenticity of the capture process.

## Phase 28 publication gate
Prepare a scoped update to the repository describing verified observations and limitations. Include the redacted evidence, audit and evidence manifests after review. Avoid publishing original identifying screenshots or registration credentials. No GitHub changes or console operations occurred in this audit. Maintainer approval remains required before publishing.
