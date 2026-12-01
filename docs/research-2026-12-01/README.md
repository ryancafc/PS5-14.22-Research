# PS5 14.22 research — December 1, 2026 publication candidate

**Status:** documentary publication candidate; no working jailbreak or new retail vulnerability demonstrated. No firmware modification or new console operation occurred during publication preparation.

## Findings

- Retail Console Information shows `26.07-14.22.00.00-00.00.00.0.1`. Both automatic system update toggles were off at capture time. Model CFI-1116A is operator-reported, not independently verified.
- Remote Play restoration and ordinary menu navigation are documented by the supplied captures and operator logs. The local MCP profile-save fix resolved a workstation-side issue, not a console security issue.
- Legacy HTML5Test displayed 338/555; HTML5Test.co displayed 363/588. These are distinct compatibility benchmarks, not a security or performance comparison.
- Supplied desktop summary records 64 passing observations (16 cases, two runs in each of Firefox and WebKitGTK). Three indicative cross-environment differences, one contextual overlap and 12 unmatched tests were identified; zero exact matched-fixture comparisons were performed.
- The Phase 27B documentary audit assessed 23 claims: 13 supported, five qualified, three unresolved, one not established and one historical-scope clarification.

## Earlier work (maintainer-reported unless otherwise indicated)

- Phases 22–23: four community repositories reviewed and pinned; local audit reported rehashing 787,329 Sony WebKit archive members and reconciling all earlier aggregate counts. Original historical local reports remain missing.
- Phase 24: WSL research environment restored; community review recorded 54 sources and 35 claims. Later review covered 62 source records, with a correction concerning secondary coverage of researcher footage. As of the November 30 review, the January 1 release target was a researcher statement, not a verified artifact. No current release-status check is implied by this publication.
- Phase 25: desktop laboratory and toolkit verification reported; original fixture bytes and raw execution logs are not included here. Only the supplied 64-observation JSON is part of this candidate.
- Phases 26–27: new retail screenshot evidence, desktop summary comparison and documentary integrity audit are included here.

## Evidence index

[Retail report](PHASE-26D-REPORT.md) · [Retail matrix](RETAIL-CAPABILITY-MATRIX.csv) · [Desktop comparison](PHASE-27A-DESKTOP-RETAIL-COMPARISON.md) · [Audit](PHASE-27B-AUDIT.md) · [Claim register](CLAIM-AUDIT.csv) · [Desktop summary](REGRESSION-TEST-RESULTS.json) · [Public evidence inventory](PUBLIC-EVIDENCE-INVENTORY.csv) · [Publication review](PHASE-28-REVIEW.md).

Screenshot references in historical reports use original filenames; the public inventory maps them to metadata-free derivatives. The third-party landing-page capture is withheld. Two private originals are not distributed; their redacted derivatives retain the relevant evidence. No credentials, proprietary firmware binaries, or exploit code are included. Hashes establish integrity of supplied bytes, not capture authenticity or independent reproducibility.

## Reference sources

- [Pinned project baseline](https://github.com/ryancafc/PS5-14.22-Research/tree/9622db46f50a8ab4cc540f39b315dd9cb0e2752e)
- [Sony WebKit catalogue](https://www.playstation.com/en-us/oss/ps5/webkit/)
- [Sony release notes](https://www.playstation.com/en-gb/support/hardware/ps5/system-software-info/)
- [Legacy HTML5Test](https://html5test.com/) and [HTML5Test.co](https://html5test.co/)

## Remaining limitations

Physical model label, exact public benchmark revision, official Sony guide access, capture provenance, source-to-retail binary mapping and independent reproduction remain unverified. No numerical jailbreak probability is justified. The project is not a jailbreak distribution.
