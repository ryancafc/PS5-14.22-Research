# Phase 27A — Desktop–retail comparison
Date: 1 December 2026
Disposition: PASS for documentary comparison; matched experimental replication not performed.

## Inputs
- REGRESSION-TEST-RESULTS.json (supplied): SHA-256 `105461b2f2f8a831b923848aa3af21091ec50e3579ecdc08d5e27376c30d838d`.
- Phase 26D evidence bundle: 17/17 listed hashes rechecked successfully.
- Desktop results: Firefox 161.0 and Epiphany 49.2-3ubuntu1 / WebKitGTK 2.52.6; two runs each, 16 checks per run. All 64 reported observations pass. All 16 IDs agree. Recorded fixture hashes match across environments; actual fixture bytes and raw logs were not supplied.

## Comparison matrix

| ID | Desktop fixture | Desktop results | Retail evidence | Classification | Screenshot |
|---|---|---|---|---|---|
| B01 | DOM template clone | 4/4 pass | No equivalent retail test documented | Not comparable | — |
| B02 | DOM dataset round trip | 4/4 pass | No equivalent retail test documented | Not comparable | — |
| B03 | UTF-8 round trip | 4/4 pass | No equivalent retail test documented | Not comparable | — |
| B04 | Structured clone | 4/4 pass | No equivalent retail test documented | Not comparable | — |
| B05 | Stable array sort | 4/4 pass | No equivalent retail test documented | Not comparable | — |
| B06 | URL search parameter decoding | 4/4 pass | No equivalent retail test documented | Not comparable | — |
| B07 | CSS Grid sizing | 4/4 pass | No equivalent retail test documented | Not comparable | — |
| B08 | Canvas 2D solid pixel | 4/4 pass | 2D graphics 24/25; exact solid-pixel fixture not run | Partial contextual overlap | 06.1-MissingFeatures.jpg |
| B09 | OffscreenCanvas 2D solid pixel | 4/4 pass | OffscreenCanvas API and 2D support not detected; exact fixture not run | Benchmark-reported difference | 06-MissingFeatures(1).jpg |
| B10 | Web Crypto SHA-256 test vector | 4/4 pass | No equivalent retail test documented | Not comparable | — |
| B11 | Dedicated worker message | 4/4 pass | No equivalent retail test documented | Not comparable | — |
| B12 | Same-origin JSON fetch | 4/4 pass | No equivalent retail test documented | Not comparable | — |
| B13 | Fresh-profile local storage | 4/4 pass | No equivalent retail test documented | Not comparable | — |
| B14 | IndexedDB read and write | 4/4 pass | IndexedDB not detected; exact read/write fixture not run | Benchmark-reported difference | 06-MissingFeatures(1).jpg |
| B15 | Explicit locale number format | 4/4 pass | No equivalent retail test documented | Not comparable | — |
| B16 | WebAssembly empty module validation | 4/4 pass | WebAssembly not detected; exact empty-module fixture not run | Benchmark-reported difference | 06.2-MissingFeatures.jpg |

## Findings
- 3 benchmark-reported differences; 1 partial contextual overlap; 12 unmatched tests; 0 exact matched-fixture comparisons.
- Retail HTML5Test.co scored 363/588, and the legacy site scored 338/555. Neither score is comparable with desktop fixture pass counts.
- The desktop suite used fresh profiles and loopback fixtures in secure contexts. Retail observations used a different public benchmark and an embedded Guide context. Hardware acceleration was not verified in the desktop lab.
- Differences may reflect API exposure, context, configuration, or benchmark implementation. They establish no specific patch, vulnerability, exploitability, or firmware binary equivalence.

## Phase 27B
A separate reviewer should verify screenshots and source provenance, and rerun ordinary compatibility observations only if useful through supported authorized access. Do not change console settings or firmware. Keep missing original fixture files and historical raw evidence unresolved. No GitHub modifications performed.
