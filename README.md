# PS5 Firmware 14.22 — Security Research & Project Horizon

**Independent PlayStation 5 firmware 14.22 security research, WebKit investigation, cross-platform engineering and AI-assisted development.**

![Research phase](https://img.shields.io/badge/Phase-50%20%2F%20100-2563eb) ![Milestone](https://img.shields.io/badge/Project-Horizon-34455e) ![Web platform](https://img.shields.io/badge/RTEC%20Hub-Web%200.3-247a60) ![Native PS5 execution](https://img.shields.io/badge/Native%20PS5%20execution-Not%20demonstrated-64748b)

**Last updated:** 2 December 2026 · **Status:** Active research · **Current stage:** Phase 50.2 (next)

> No working jailbreak, verified downgrade method or arbitrary native code execution on retail firmware 14.22 has been demonstrated by this project. RTEC Hub is a locally hosted browser application, not a native PS5 application.

---

## About the Project

Welcome to **PS5 14.22 Jailbreak Research**, an independent research initiative dedicated to investigating the security architecture, vulnerabilities and potential homebrew capabilities of PlayStation 5 system software version **14.22**.

The project now also includes **RTEC Hub**, a browser-based application platform, and **RTEC Native Core**, a separate portable C development effort. Project Horizon brings these engineering and research workstreams together without treating browser execution as evidence of native execution.

Our goal is to bring together developers, security researchers and AI-assisted research workflows to better understand the technical challenges involved in PS5 security research.

The project focuses on:

- WebKit browser security and memory safety
- Public vulnerability and CVE analysis
- PS5 firmware architecture
- Browser functionality and security restrictions
- Research into existing publicly documented exploits
- AI-assisted source code analysis
- Reproducible security testing
- Documentation and collaboration
- Locally hosted browser applications, compatibility testing and reproducible engineering
- Portable native software development in supported desktop environments

**This is an experimental research project, not a released jailbreak.**

## Latest update — 2 December 2026

**Phase 49 development is complete. Phase 50 — Project Horizon — has begun.**

The latest work expands the original firmware investigation into a practical research and engineering platform. The project retains two distinct execution environments: the retail PS5 User’s Guide browser and the portable native framework running on supported development hosts. Neither implies a retail jailbreak.

### Recent milestones: Phases 46–49

| Phase | Milestone | Evidence and limits |
|---|---|---|
| 46 | RTEC Native Core 0.3.0 | Maintainer-reported portable C framework, desktop builds and stress tests across Linux, Windows and FreeBSD. PS5-target relocatable object compilation reported; no retail linking or execution demonstrated. Exact source baseline still needs verification for Horizon. |
| 47 | Physical console and browser validation | Retail firmware 14.22 confirmed; local HTML/JavaScript application, Canvas 2D and saved catalog restoration observed. |
| 48 | RTEC Hub Web 0.2 | Browser research suite, application tests, reconstructed PNG capture and JSON reports sent to the local host. Final PS5 report: 22/22 checks passed. |
| 49 | RTEC Hub Web 0.3 | Product-focused dashboard, application library, icons, shared catalog, repository, launcher and desktop administration. Release packaging complete; selected physical acceptance tests remain open. |
| 50.1 | Project Horizon baseline audit | Web 0.3 archive and available reports reviewed; rollback baseline frozen. Unified architecture is the next task. |

The earlier dated publications below remain historical records. This update summarizes the recent milestones for which evidence is available; it is not a complete phase-by-phase reconstruction of Phases 20–45.

### RTEC Hub Web 0.3

RTEC Hub is a locally hosted web application platform developed for use through the PS5 browser and ordinary desktop browsers. The PS5 remains on its existing firmware; the host serves HTML, CSS, JavaScript and reviewed local web applications.

- Console-oriented dashboard with animated navigation and custom branding.
- Application metadata, categories, favourites and custom image icons.
- Web application launcher and local repository.
- Explicit desktop-to-console library synchronization with revision conflict protection and backups.
- Separate desktop administration interface and developer research workspace.
- Reconstructed webpage capture and JSON reporting over the local network, without requiring Remote Play for these captures.

**Verified scope:** physical PS5 captures show Home, Library, Repository and Settings rendering, legacy catalog migration, shared library revisions 2–4 and custom icon rendering. Repository publication, end-to-end launcher use and final desktop administration acceptance remain outstanding on physical devices.

The capture system reconstructs webpage content; it cannot read the PS5 framebuffer, capture games or access native system screens. The repository registers web addresses, not native console packages. The current server uses local IP restrictions and unencrypted HTTP, not strong account authentication; it must remain on a trusted private network.

### Research validation

| Metric | Result |
|---|---:|
| Available Web 0.2 automated reports | 5 |
| Passed checks across those reports | 88/88 |
| Recorded page errors in those reports | 0 |
| Final Web 0.2 PS5 acceptance checks | 22/22 |
| Final Web 0.2 PS5 suite duration | 8.901 s |
| Extended catalog serialization cycles, final PS5 run | 10,000/10,000 |
| Extended LocalStorage cycles, final PS5 run | 1,000/1,000 |
| Web 0.3 grouped local release checks | 22/22 |
| Web 0.3 release checksum verification | 21/21 |

The 88 checks include repeated workloads and a Windows comparison run; they are not 88 unique test cases. The Web 0.3 release checks are local host/package tests, not a new PS5 device acceptance report. The final Web 0.2 device report and Web 0.3 packaging evidence must not be conflated.

### Observed browser capabilities

| Technology | PS5 firmware 14.22 (tested HTTP context) | Windows comparison browser |
|---|---|---|
| JavaScript | Available | Available |
| Canvas 2D | Available | Available |
| LocalStorage | Available | Available |
| Direct Gamepad API | Not detected | Detected |
| WebAssembly | Not detected | Detected |
| IndexedDB | Not detected | Detected |
| Secure context | No | No |

These are observations from the tested browser contexts, not a universal inventory of the firmware. D-pad events reached the webpage in testing; focused Cross activation was not confirmed. Native access and hardware-level execution remain unverified.

### Release baseline and provenance

| Artifact | Status |
|---|---|
| `RTEC-Hub-Web-0.3-Release.zip` | Locally packaged; 22 files, 66,462 bytes |
| `Project-Horizon-Phase-50.1-Audit.md` | Local baseline audit and development charter |
| RTEC Native Core 0.3.0 | Earlier maintainer-reported release; exact source verification pending |

Web 0.3 release SHA-256: `b34946af6d1432a1b94afd0e59fb2bdc5df21a0a38dc7d237b7925dc97b12847`.

The latest summaries are based on maintainer-supplied console captures, JSON reports, local release validation and the Phase 50.1 audit. These are not independent third-party replications. The archive and audit named above are local artifacts; their publication in this repository has not been established. No new repository paths or download links are asserted until the files are actually uploaded.

---

## Project Horizon — Phase 50

**The halfway milestone of the planned 100-phase research programme.**

Project Horizon aims to consolidate the existing work into a coherent, locally hosted application platform, portable native framework and evidence-driven research programme. The five principal workstreams are RTEC Platform 1.0, RTEC Entertainment, RTEC Native Core 1.0, RTEC Server 1.0 and the PS5 Research Grand Assessment.

### Development roadmap

| Stage | Deliverable | Status |
|---|---|---|
| 50.1 | Comprehensive project audit and baseline freeze | Assessed; outstanding evidence tracked |
| 50.2 | Unified architecture, API contracts and threat model | Next |
| 50.3 | RTEC Server core | Planned |
| 50.4 | Database and shared storage | Planned |
| 50.5 | Application package standard | Planned |
| 50.6 | Application SDK and documentation | Planned |
| 50.7 | Application distribution, updates and rollback | Planned |
| 50.8 | Premium console interface | Planned |
| 50.9 | Media playback engine and codec validation | Planned |
| 50.10 | Media Centre | Planned |
| 50.11 | File and transfer centre | Planned |
| 50.12 | Original interactive web games | Planned |
| 50.13 | Advanced browser graphics engine | Planned |
| 50.14 | Native Core 1.0 development | Planned; source baseline required |
| 50.15 | Cross-platform interoperability | Planned |
| 50.16 | Desktop Control Centre | Planned |
| 50.17 | Security and data protection | Planned |
| 50.18 | Extended performance and reliability testing | Planned |
| 50.19 | PS5 Research Grand Assessment | Planned |
| 50.20 | Project Horizon 1.0 release | Planned |

### Acceptance targets — not yet achieved

| Target | Planned requirement |
|---|---|
| Automated verification | 250+ meaningful checks, with distinct cases separated from repeated operations |
| Controlled stress testing | 100,000+ bounded operations |
| Applications | 10+ functional web applications |
| Continuous stability | Two-hour soak test |
| Compatibility | Windows, Linux, FreeBSD and PS5 browser where applicable |
| Release | Reproducible package, documented limits, migration and rollback validation |

Horizon will preserve previous releases and user data, constrain application and file access, and avoid relying on unverified browser APIs. Media playback depends on codec testing. Native PS5 execution is a separate unresolved research objective and is not a Horizon release criterion.

---

## Historical research — 19 November 2026 (Phases 1–19)

**Status: Research resumed. No PS5 firmware 14.22 jailbreak or native UAF on retail PS5 has been demonstrated.**

The **15 November publication below is the historical Phase 1–10 milestone**, not the final project state. Further work through **Phases 11–18** covered benign console browser checks, evidence review, Sony WebKit source, an instrumented Linux upstream heap-use-after-free comparison, and successful retail User's Guide diagnostics. **Phase 19 was prepared but not run.**

- **[Project closeout and full phase index](docs/PROJECT-CLOSEOUT-2026-11-19.md)** — phases 1–19, status, provenance, limits.
- **[Phases 11–14: retail baselines, claims and Canvas witness](docs/PHASES-11-14-RETAIL-CLAIMS.md)** — 10/10 and 42/42 benign checks; 20/13-claim reviews; two reported reentrancy witnesses.
- **[Phases 15–16: controlled Linux AddressSanitizer research](docs/PHASES-15-16-LINUX-ASAN.md)** — upstream vulnerable-build UAF report and patched-build comparison; **not** a PS5 UAF.
- **[Phase 17: Sony published WebKit 14.00 audit](docs/PHASE-17-SONY-SOURCE-AUDIT.md)** — missing post-conversion guard pattern and source-feature defaults; no 14.22 binary mapping.
- **[Phase 18: retail PS5 capability observations](docs/PHASE-18-RETAIL-CAPABILITY-TESTS.md)** — seven observed tests received through a local HTTPS User's Guide page.
- **[Phase 19: planned test, stopped](docs/PHASE-19-STOPPED.md)** — test HTML created and hashed; no recorded MiniBrowser results.
- **[Evidence register for Phases 11–19](docs/PHASES-11-19-EVIDENCE-REGISTER.csv)** — each claim's verification class and limitation.

All new entries are **documentation syntheses of user-supplied reports**, not uploads of the original source archives, ASan logs, raw test programs or console binaries. These historical records remain available for reproducibility; current research is active.

---

## Historical research — 24 November 2026

Research has resumed with a Kali Linux static-analysis environment. The maintainer reports the following milestones from local Codex-assisted work; independent replication is welcome.

| Milestone | Reported result |
|---|---|
| Analysis environment | Ghidra 12.2, Java 25.0.5, Gradle 9.2.1 verified |
| Standard ELF test | Linux sample imported, disassembled and decompiled |
| GhidraProspero | Loader registration verified; dynamic-table parsing defect repaired with backup |
| Compatible public PS5 sample | 165 imports across six libraries; 567/567 relocations applied |
| elfldr v0.28 | Entry point recovered, source-backed annotations added, 123 initialized function bodies decompiled |
| Firmware container | Official 14.22 SLB2 structure and extraction identity checked; original and extracted SHA-256 hashes preserved |
| Evidence preservation | Six local notes, repair artifacts, backups and annotated project snapshot saved; snapshot reopened successfully |

The original ABI-0 homebrew ELF was not a valid test of the specialized Prospero loader. A separate compatible public sample was used for validation. Protected firmware 14.22 executable code remains unanalysed. No working jailbreak has been demonstrated. The local evidence bundle has not been independently reviewed or uploaded here.

### External references incorporated locally

- [ccclosed/ps5-1422-research](https://github.com/ccclosed/ps5-1422-research) — third-party firmware-container research; claims require independent validation.
- [karter-captain/ps5-14.22-browser-probes](https://github.com/karter-captain/ps5-14.22-browser-probes) — browser diagnostics reference, not proof of exploitation.
- [GhidraProspero](https://github.com/shadps5-emu/GhidraProspero) and [elfldr](https://github.com/ps5-payload-dev/elfldr) — upstream analysis references.

### Research status tracking

See [jailbreak possibility status](exploits/jailbreak-possibility-percentage.txt). No numerical probability can be justified by current evidence; commit activity is not a measure of exploitability.

---

## Historical research publication — 15 November 2026

**All 10 planned phases are reported complete — 57 Windows-local research deliverables.** The reported Phase 9 review concluded **PASS WITH QUALIFICATIONS**; Phase 10 concluded **PUBLICATION READY WITH QUALIFICATIONS**.

**Main findings**

- The [published Sony WebKit 13.x and 14.x source groups](https://www.playstation.com/en-us/oss/ps5/webkit/) differ by **985 added, 2 removed, 54 content-changed and 393,117 unchanged paths** in the local hash-based comparison. The corrected Phase 9 audit reported **787,329 ZIP members rehashed** and zero final classification discrepancies.
- Of the 54 changed files, **27** are in production-source trees; **26 of those 27** have upstream path counterparts, but **none** matched exactly at the sampled upstream revisions. No public advisory in the reviewed sample was directly linked to a verified Sony change.
- The public [Relapse implementations](https://github.com/ntfargo/Relapse-Exploit) list support through **13.60**. The reason they do not document support for 14.00 remains **unknown**.
- A dated [researcher attribution](https://teapawt.net/Sonic_Iso/status/2109626943213638032) associates an S3-resume hypervisor fix with **14.10**; the first fixed retail build is **unverified**. Later [press reporting published 27 October 2026](https://www.tomshardware.com/video-games/playstation/hacker-awarded-usd50k-bounty-for-reporting-bug-to-sony-that-allowed-ps5-linux-exploit-move-sparks-backlash-from-jailbreaking-community) cites 14.20 but does not supply an independent first-fixed-build demonstration.
- The [MewX firmware index](https://github.com/MewX/ps5-official-firmware-list) and a reported Midnight archive record distinguish 14.10 standard-update and recovery digests. A repeated recovery digest in the PS5 Developer Wiki's standard update row is the **leading metadata-error hypothesis**; authentic package bytes have not been hashed.
- Sony [announces security fixes in 14.22](https://www.playstation.com/en-gb/support/hardware/ps5/system-software-info/) without identifying the exact vulnerabilities in its general public notes. **This project has not demonstrated a 14.22 jailbreak**.

### Read the completed public research publication

| Publication document | Description |
|---|---|
| [Final research dossier](docs/FINAL-RESEARCH-DOSSIER.md) | Consolidated findings, sources, uncertainties and final conclusions |
| [Executive summary](docs/EXECUTIVE-SUMMARY.md) | Concise project findings |
| [Public evidence register](docs/FINAL-EVIDENCE-REGISTER.csv) | Claim-by-claim source, classification and limitation register |
| [Reproducibility & integrity](docs/REPRODUCIBILITY-AND-INTEGRITY.md) | Source archive and checksum methodology, audit history |
| [Unresolved questions](docs/UNRESOLVED-QUESTIONS.md) | Research gaps and material needed to resolve them |
| [Research status](docs/RESEARCH-STATUS.md) | Ten-phase history and published notes |
| [Publication manifest](docs/PUBLICATION-MANIFEST.md) | Published file inventory and provenance limits |

**Publication provenance:** The documents linked above are **GitHub publication syntheses**, not direct uploads of the eight original Windows-local Phase 10 files. The original local ZIPs, full 336 MB file inventory, detailed CSVs and all 57 local phase reports are not in this repository. File-comparison and audit metrics are described as *results reported by the Codex local workflow*, not independent third-party replication.

**Historical research limitations (Phases 1–10):** No retail firmware download, console access, exploit execution or payload deployment occurred in these reported phases. A source-difference finding does **not** prove a named fix or working jailbreak in retail firmware 14.22.

---

## Current Research Status

| Research component | Status |
|---|---|
| Ghidra and GhidraProspero | Validated on public samples (maintainer report) |
| 14.22 PUP container | Hashes and extraction verified (maintainer report) |
| Protected 14.22 executable code | Not analysed |
| Historical public exploit research | Documented with pinned source references |
| Firmware release and patch attribution | Documented; key fix boundaries unresolved |
| Sony 13.x vs 14.x WebKit source comparison | Locally reproduced and audited (reported) |
| Changed-source classification | Completed |
| Upstream WebKit provenance | Bounded sampling completed; exact change origins unverified |
| 14.10 package metadata discrepancy | Corroborated catalogue conflict; original bytes unverified |
| Phase 9 independent evidence audit | PASS WITH QUALIFICATIONS (reported) |
| Phase 10 final research draft | PUBLICATION READY WITH QUALIFICATIONS (reported) |
| Retail 14.22 User’s Guide browser | Benign local web applications and persistence observed |
| RTEC Hub Web 0.2 | Final PS5 report: 22/22 checks passed |
| RTEC Hub Web 0.3 | Local release checks passed; final physical acceptance outstanding |
| RTEC Native Core 0.3.0 | Portable desktop development reported; exact baseline pending verification |
| Project Horizon | Phase 50.1 assessed; Phase 50.2 next |
| Arbitrary native execution on retail PS5 14.22 | **Not demonstrated** |
| Complete 14.22 jailbreak | **Not demonstrated** |

## Research Objectives

### 1. Understand Firmware 14.22

Investigate the firmware's publicly observable characteristics, supported browser features and differences from previously researched versions.

Document findings and identify areas requiring further investigation.

### 2. Analyse Existing Security Research

Review publicly available PS5 security research, including findings associated with previous firmware versions.

Research topics include:

- Use-after-free vulnerabilities
- Memory corruption
- WebKit security fixes
- Browser sandboxing
- Runtime memory protections
- Exploit mitigations
- Firmware-specific differences

Findings from other firmware versions must be independently validated before being described as applicable to 14.22.

### 3. AI-Assisted Security Research

Use AI models as research assistants for:

- Reading and explaining complex source code
- Reviewing technical documentation
- Identifying inconsistencies in existing research
- Comparing public vulnerability reports
- Developing safe experimental test plans
- Analysing crash reports
- Producing reproducible technical reports

AI-generated conclusions are **not considered verified evidence** without independent review.

### 4. Develop a Public Research Knowledge Base

Maintain accessible documentation for researchers interested in PS5 firmware security.

The repository aims to record successful experiments, unsuccessful experiments, technical limitations and open questions.

Sharing failed experiments is important because it prevents researchers from repeatedly investigating the same unsuccessful approaches.

## Existing Research

This initiative draws inspiration from earlier PlayStation 5 security research, particularly:

**[PS5 14.20 Jailbreak Research — devravik](https://github.com/devravik/PS5-14.20-Jailbreak-Research)**

The referenced project documents experiments involving WebKit, browser memory safety and CVE-2026-43720.

However, these reports concern firmware 14.20.

**Results documented for 14.20 must not be assumed to work on 14.22.**

Any adapted code, research or documentation should be appropriately attributed and used in accordance with its original licence.

## Research Methodology

Our research follows five stages.

### Stage 1 — Reconnaissance

Document the target firmware, browser environment and publicly observable system characteristics.

### Stage 2 — Source Analysis

Compare available source code, vulnerability advisories and previous security research.

### Stage 3 — Hypothesis Development

Form research questions supported by technical evidence rather than speculation.

### Stage 4 — Controlled Validation

Conduct authorised, non-destructive tests in appropriate environments, recording results and limitations.

### Stage 5 — Documentation and Review

Publish findings with reproducible evidence and clearly distinguish observations from interpretations.

## Proposed Repository Structure

The following directory structure is planned and may change as the project develops.

| Directory | Purpose |
|---|---|
| `docs/` | Technical documentation and research notes |
| `research/` | Investigations, hypotheses and findings |
| `cve-analysis/` | Public vulnerability reviews |
| `webkit/` | Browser research and source analysis |
| `tests/` | Safe, reproducible test cases |
| `results/` | Experiment results and logs |
| `tools/` | Research and analysis utilities |
| `ai-research/` | AI-assisted reviews and verification |
| `references/` | External sources and acknowledgements |

Directories will be added when corresponding research or tools are available.

## Research Verification Standards

All major findings should include:

1. The firmware version tested.
2. A clear description of the experiment.
3. The expected and observed results.
4. Relevant logs or other supporting evidence.
5. Reproduction conditions.
6. Known limitations.
7. Independent confirmation, where available.

Findings will use these status labels:

| Status | Meaning |
|---|---|
| Proposed | Hypothesis awaiting testing |
| Investigating | Research or testing in progress |
| Observed | Behaviour recorded in an experiment |
| Reproduced | Result repeated under documented conditions |
| Independently verified | Confirmed by a separate researcher |
| Inconclusive | Insufficient evidence |
| Blocked | Progress prevented by a documented limitation |
| Disproven | Evidence contradicts the hypothesis |

**AI-generated explanations, hypotheses and code do not automatically qualify as confirmed findings.**

## How to Contribute

Contributions from researchers, developers and interested community members are welcome.

You can contribute by:

- Reviewing public vulnerability reports
- Correcting inaccurate documentation
- Sharing reproducible research findings
- Identifying missing references
- Providing safe proof-of-concept tests in isolated environments
- Reviewing AI-generated technical analysis
- Improving research tools and documentation

Before opening a pull request, provide a clear description of your changes and any supporting evidence.

Avoid submitting unverified claims or reporting a complete jailbreak without independently reproducible proof.

## Responsible Security Research

This project is intended for educational, defensive and authorised security research.

Research must be conducted only on systems you own or have permission to test.

Contributors should:

- Respect applicable laws and security research guidelines.
- Avoid testing against other people's devices or services without permission.
- Avoid publishing private keys, credentials or personal information.
- Clearly disclose experimental risks.
- Follow responsible vulnerability disclosure practices.
- Avoid presenting unstable code as safe for public use.

Research software may cause browser crashes, application instability or data loss. Experimental work should not be performed on valuable devices without understanding the risks.

## Frequently Asked Questions

### Is RTEC Hub a native PS5 homebrew application?

No. RTEC Hub runs as locally hosted web content within the existing PS5 browser environment. The portable Native Core is a separate development project. Neither demonstrates arbitrary native execution on firmware 14.22.

### Does Project Horizon mean a jailbreak is halfway complete?

No. Phase 50 is the halfway point of the project's planned 100-phase development roadmap, not a numerical estimate of exploitability or jailbreak progress.

### Is there a working PS5 14.22 jailbreak in this repository?

No. This repository does not currently provide or claim to demonstrate a working 14.22 jailbreak.

### Can firmware 14.22 be downgraded to 13.60?

This project does not provide a verified downgrade procedure. Research into firmware vulnerabilities should not be confused with a working downgrade method.

### Can AI discover a new PS5 vulnerability?

AI can assist researchers by reviewing code, finding inconsistencies and generating hypotheses. However, practical discoveries require appropriate testing and independent verification.

### Will this project release a jailbreak?

There is no confirmed release schedule. A public jailbreak cannot be promised as a result of this research.

### Can beginners contribute?

Yes. Documentation, source verification, testing methodology and technical writing can all benefit from community contributions.

## Disclaimer

This project is not affiliated with, endorsed by or sponsored by Sony Interactive Entertainment.

PlayStation and PS5 are trademarks of their respective owners.

All research is provided for educational and informational purposes.

The authors and contributors make no guarantee that any vulnerability is exploitable, that a jailbreak will be developed or that experimental software will function safely.

**Research first. Verify everything. Document the results.**

---

**PS5 Firmware 14.22 — Security Research Initiative · Project Horizon**

*Independent research. Open collaboration. Evidence-driven development.*


## Research update — December 1, 2026 (Phases 22–28)

A new [research publication candidate](docs/research-2026-12-01/README.md) documents evidence recovery, laboratory validation, Remote Play restoration, retail firmware 14.22 browser observations, and a documentary audit. The retail browser displayed HTML5 compatibility scores of 338/555 and 363/588 in separate benchmarks. The supplied desktop summary recorded 64/64 successful checks, but no identical desktop–retail fixture comparison was performed. The evidence does not establish a new retail vulnerability or working jailbreak. Historical evidence gaps and source-to-binary mapping remain unresolved.
