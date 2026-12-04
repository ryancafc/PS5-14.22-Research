# PS5 14.22 Research — Phase 26D

**Date:** 1 December 2026  
**Scope:** Consolidate Phase 26B–C retail observations and preserve supplied screenshots.  
**Disposition:** PASS WITH QUALIFICATIONS — evidence package assembled; independent experimental replication pending.

## Evidence integrity

14 supplied JPEG captures were inspected, each 1280 × 720 pixels; all original SHA-256 digests are distinct. The evidence inventory records original filenames, hashes, lengths and bundled derivatives. These digests authenticate the bytes supplied to this conversation, not the original capture process, timestamps or local workstation files. Twelve images are byte-identical copies. Two images have opaque privacy redactions applied to new PNG derivatives, with original and derivative hashes separately recorded. Originals with identifying information are not included. No PSN credentials or registration files were collected. The bundle is a research record, not proof of authenticity of the full upstream capture process.

## Console and connection

The Console Information image displays system software `26.07-14.22.00.00-00.00.00.0.1`, consistent with the operator's pasted Remote Play status (`14220000`). The model CFI-1116A remains operator-supplied. The pasted status reported a live session, 29.5 FPS, frame age 0.03 s, zero watchdog trips and no last error. These status values are operator-provided text, not separately captured machine output. Controller press commands were reported accepted; successive menu screenshots document navigation, although individual press-to-frame causality was not instrumented. Both automatic update toggles are visually off. No update or console modification was reported. Automatic update settings do not rule out manual updates.

## Retail browser baseline

Cookies, JavaScript and cross-site tracking prevention are enabled in the observed settings. The Guide context displayed a third-party landing page, not the official Sony guide; the route used to reach the page is not independently verified. A subsequent supplied image shows a multilingual external example page rendering. No exploit link execution was reported. The legacy HTML5Test page displayed 338/555 points; its notice states that it has not been updated since 2016. HTML5Test.co displayed 363/588 points and identified Sony PlayStation 5. Different test sets mean scores should not be treated as a change in performance or security. JavaScript execution is consistent with successful benchmark completion.

The missing-feature screenshots record benchmark-reported negatives including WebAssembly, WebGL, WebGL 2, WebGPU, Offscreen Canvas API, WebRTC, IndexedDB, Service Workers and Web Audio API. These are context-specific results, not proof that implementations are absent from firmware. HTML parsing of inline MathML and actual MathML support are distinct benchmark questions. JPEG support is also reported negative in a particular 2D graphics test, not proof that the console cannot display JPEG images. The 26/32 security category is a standards-feature score, not a security rating.

## Comparison and limitations

WebGL and OffscreenCanvas negatives are consistent with the previously documented Phase 18 results, but the historical raw records remain missing. The current browser observations are not directly equivalent to the Phase 25 desktop fixtures: the original desktop result files were not supplied to this chat, and the benchmarks differ. Do not infer specific vulnerabilities, source-to-binary mapping, exploitability or jailbreak compatibility from these observations. No new vulnerability or working jailbreak has been demonstrated by Phase 26.

## Phase 27 acceptance criteria

- Verify all bundled file hashes and distinguish originals from derivatives.
- Have a separate reviewer check the transcriptions against the captures, including the two benchmark totals and firmware version.
- Obtain the Phase 25 desktop result matrix if direct comparison is desired, and compare only equivalent tests and conditions. Record unmatched tests as not comparable.
- If repeating the retail benchmark, use normal authorized access, capture the test identity and result, and record any differences rather than forcing agreement. Do not modify firmware or execute exploit payloads.
- Review the bundle for privacy and provenance before any publication. Do not commit or push without explicit approval.

## Open questions

Official guide access, physical model verification, exact benchmark implementation versions, independent reproduction, historic raw evidence, and retail compiled-code provenance remain unresolved. The screenshots establish an ordinary browser baseline only.
