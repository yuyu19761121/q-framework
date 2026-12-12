# Q-Framework × Temporal Möbius

**Languages:** **English** · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md)

**Compute-state virtualization and adaptive flow control for heterogeneous AI infrastructure.**

Designed to keep AI computation progressing through GPU memory pressure and interruptions, with verified recovery in bounded tests.

**Open evidence. Proprietary core.**

[![Single GPU 1080p: 10/10 native segments](https://img.shields.io/badge/Single_GPU_1080p-10%2F10_native_segments-238636)](docs/claim-ledger.md) [![Final video: 5 seconds / 120 frames](https://img.shields.io/badge/Final_video-5s%20%2F%20120_frames-238636)](docs/claim-ledger.md) [![Recorded CUDA OOM: zero in this run](https://img.shields.io/badge/Recorded_CUDA_OOM-0_in_this_run-238636)](evidence/claims-public-rc4.3.json) [![Cross-GPU rebirth: verified recovery](https://img.shields.io/badge/Cross--GPU_rebirth-Verified_recovery-238636)](whitepaper/Q-Framework-RC4.5-Cross-GPU-Rebirth-Integrity-ZH-TW.md)

[**Engineering evidence**](docs/claim-ledger.md) · [AI-readable evidence (JSON)](evidence/claims-public-rc4.3.json) · [Whitepapers — six languages](whitepaper/README.md) · [Windows beta and downloads](docs/windows-beta-application.md) · [Official site](https://qframework.tw/)

## Enterprise workstations: standby capacity is not pooled VRAM

Two independent 96 GB GPUs provide 192 GB installed, but standby capacity and time slicing do not automatically enlarge a single job's accessible memory. Q Series is designed to complement supported hardware across tiers, improving feasible workloads and the cost per successful computation. A bounded same-host two-GPU experiment completed two independent videos without a dedicated standby. [Read the workstation whitepaper supplement](whitepaper/public-20261208/DEV13-C4-C5-Public-r2-EN.md).

## Evidence at a glance

| Matched single-card comparison | Without QmRNA guard | With QmRNA guard |
|---|---|---|
| RTX 2080 Ti 22GB; H3, 480×832, 36 frames, 10 steps; same reference and seed | PRE-OOM intervention; expected MP4 not produced | Ten steps completed; MP4 produced |

PRE-OOM is a preventive intervention, not a CUDA hard OOM. [See the controlled comparison and its limits](docs/claim-ledger.md).

**Separate verified 1080p-class result:** a single memory-expanded RTX 2080 Ti 22GB completed 10/10 native 1088×1920 segments and delivered a 1080×1920, five-second, 120-frame MP4 without upscaling, with zero recorded CUDA OOM in that run. Total elapsed time was 1h 39m 16s; this was segmented execution, not one-pass 120-frame inference. Visual-quality review remains pending.

[<img src="assets/public-gallery/en/single-vs-multi-gpu.webp" alt="Illustrative single-GPU and multi-GPU Q-Framework overview" width="700">](docs/visual-gallery.md)

*Illustrative overview, not recorded benchmark footage or a matched 4K A/B comparison.* [Public live compute viewing page](https://studio.havefun.buzz/customer-live/) · [Live evidence relay documentation](streaming/youtube-live/README.md)

## Windows beta applications — 14 days

Request test access by email: [luciferlai1976@gmail.com](mailto:luciferlai1976@gmail.com?subject=HAVEFUN%20Q%20Series%20Windows%20Beta%20Application). Invitation codes are provided privately by the project owner; no code is published on GitHub. The R10 installer is available from the official website; invitation activation is still pending. [Application details and release status](docs/windows-beta-application.md).

**[Download Windows R10 EXE](https://studio.havefun.buzz/customer-live/downloads/windows/r10/HAVEFUN-Q-Setup-Windows-x64-RC5-R10.exe)** · [Official download center](https://studio.havefun.buzz/customer-live/downloads/index.html) · [Traditional Chinese PDF user guide](docs/downloads/HAVEFUN_Q_Series_Windows_R10_User_Guide_zh-TW.pdf)

## Latest public whitepapers — six languages

[**Whitepaper library**](whitepaper/README.md) — RC4/RC5, revised DEV13 C4/C5, and the historical, Möbius and Mac research companion. Historical publications are retained; private review originals are not published.

- [RC4 / RC5 | From engineering regression to complete video delivery](whitepaper/public-20261208/RC4-RC5-Public-EN.md) · [PDF](whitepaper/public-20261208/RC4-RC5-Public-EN.pdf)
- [DEV13 C4 / C5 | Evidence for computation continuity, performance and quality](whitepaper/public-20261208/DEV13-C4-C5-Public-r2-EN.md) · [PDF](whitepaper/public-20261208/DEV13-C4-C5-Public-r2-EN.pdf)
- [Historical whitepaper and platform companion | RC1–RC4.5, Möbius and macOS](whitepaper/public-20261208/Historical-Continuity-Platform-Companion-EN.md) · [PDF](whitepaper/public-20261208/Historical-Continuity-Platform-Companion-EN.pdf)


**Single-GPU H3 successes · Four-GPU production · Heterogeneous supercomputer neural network**

HAVEFUN's Q-Framework is **not only a multi-GPU system**. Actual native MiniMax H3 video tests have **succeeded on a single memory-expanded RTX 2080 Ti 22 GB GPU**. QmRNA's low-memory execution control, computation-state continuity, and Temporal Möbius scheduling address both *whether a task can finish* and *how a heterogeneous system should execute it*.

### October 31, 2026: Native 4K AI video produced through OOM prevention and compute rebirth

**We have moved beyond native 4K computation experiments to a real native-resolution H3 MP4 output.** Our existing OOM-prevention and cross-device recovery capabilities have supported real high-resolution video delivery. This is a practical milestone for HAVEFUN Q-Framework × Temporal Möbius, not just a theoretical architecture. [Read the inventor-led RC4.5 whitepaper (Traditional Chinese)](whitepaper/Q-Framework-v1.0-RC4.5-ZH-TW.md).

### Verified Cross-GPU Rebirth Following Unexpected Power Loss

**Following a real power-interruption event, HAVEFUN Temporal Möbius demonstrated native H3 state recovery across GPUs: identical SHA-256 before and after state transfer, 2/2 remote replica checks passed, and native H3 GPU computation resumed successfully.** This is more than restarting a process—it is a verifiable recovery of native computation state. [Read the Cross-GPU Rebirth Integrity Report (Traditional Chinese)](whitepaper/Q-Framework-RC4.5-Cross-GPU-Rebirth-Integrity-ZH-TW.md).

### Demonstrated results

- **New: single-card 1080p final H3 video:** 10/10 native high-resolution segments and a verified complete five-second 1080×1920 film on one memory-expanded 22GB RTX 2080 Ti, no recorded OOM, no upscaling.

- **Single GPU, QmRNA feasibility:** On A1 (RTX 2080 Ti 22,528 MiB), a matched 36-frame, 10-step H3 test completed and produced an MP4 with QmRNA Pre-step Guard. The unguarded baseline hit a **PRE-OOM** intervention at step 1 and did not produce its expected single-worker MP4. PRE-OOM is not a CUDA hard OOM.
- **Single GPU, real H3 media:** Jobs **#370/#371** produced native H3 short videos on A0. **#365** also finished a complete **15-second / 360-frame** assembled video using *one A0 GPU*, rendering ten sequential 36-frame segments. Total elapsed time was **3h 12m 08s**; nine native CUDA OOM attempts required resubmission of the corresponding segments. It was **not** a single 360-frame sampler or an OOM-free run.
- **Four GPUs, rapid production:** Job **#361** delivered a **15-second / 360-frame / 480×832 / 24fps** video in **14m 37s** end to end using four independent RTX 2080 Ti workers and CPU editing.
- **Controlled reproducibility research:** separate bounded consistency tests were completed; internal runtime design and measurements are not disclosed.
- **Mixed Windows/Mac research:** separate verifiable math sharding, model-response, and bounded weight-training results.

**26 October 2026 — verified single-GPU H3 1080p-class breakthrough:** A single memory-expanded **RTX 2080 Ti 22GB** completed **10/10 native 1088×1920 H3 RS segments** and assembled the final **1080×1920, 5-second, 120-frame, 24fps MP4**, with **zero recorded CUDA OOM** and **no upscaling**. The complete run took **1h 39m 16s**; five seconds is playback duration, not generation latency. Native-RS and final-film receipts are verified; visual quality awaits owner review. The owner-reported unassisted H3 OOM comparison remains separately uncorrelated. [Evidence](docs/claim-ledger.md).

### New whitepaper: RC4.5 Inventor's Vision (Traditional Chinese)

[**Read RC4.5: We Are Redefining the Future of AI Computation**](whitepaper/Q-Framework-v1.0-RC4.5-ZH-TW.md)

**Beyond OOM. Beyond Hardware. Beyond Boundaries.** Our inventor-led story connects the industry's three economic challenges—hardware cost, interrupted computing, and stranded capacity—with our native high-resolution AI achievements, Compute Rebirth research, heterogeneous collaboration, and technology licensing / compute service / network business opportunities. The public version protects proprietary BlackBox implementation details.

### Multi-node compute roadmap

[Public architecture & staged eight-device roadmap](site/multi-node.html) · [Engineering plan](docs/multi-node-roadmap.md) · [Architecture screenshot](assets/multi-node-plan.png). **Four-GPU video delivery is verified; four macOS Brain + four Windows Worker hosts are a target, not a completed eight-host demonstration.**

### Public image gallery (ZH / EN / JA)

[**Open the 9-image gallery**](docs/visual-gallery.md) — recruitment posters, complete architecture diagrams, and single-GPU versus multi-GPU operation comparisons in three languages. The images are illustrative; validated results and planned features remain separately labeled.

### RC4.4 owner review draft (Traditional Chinese, 30 October 2026)

[Read the RC4.4 review draft](whitepaper/Q-Framework-v1.0-RC4.4-ZH-TW-REVIEW.md) · [RC4.4 review PDF](whitepaper/Q-Framework-v1.0-RC4.4-ZH-TW-REVIEW.pdf). **Review edition only, not a replacement for the approved RC4.3 five-language whitepapers.** Focus: measurable native 4K H3 operation without CUDA HARD OOM, plus bounded distributed compute, recovery and checkpoint evidence. Final video delivery is a separate criterion.

### RC4.3 technical whitepapers (full-length)

| Language | Markdown | PDF |
|---|---|---|
| English | [Full whitepaper](whitepaper/Q-Framework-v1.0-RC4.3-EN.md) | [PDF](whitepaper/Q-Framework-v1.0-RC4.3-EN.pdf) |
| 繁體中文 | [技術白皮書](whitepaper/Q-Framework-v1.0-RC4.3-ZH-TW.md) | [PDF](whitepaper/Q-Framework-v1.0-RC4.3-ZH-TW.pdf) |
| 日本語 | [技術白書](whitepaper/Q-Framework-v1.0-RC4.3-JA.md) | [PDF](whitepaper/Q-Framework-v1.0-RC4.3-JA.pdf) |
| Español | [Documento completo](whitepaper/Q-Framework-v1.0-RC4.3-ES.md) | [PDF](whitepaper/Q-Framework-v1.0-RC4.3-ES.pdf) |
| Português (Brasil) | [Documento completo](whitepaper/Q-Framework-v1.0-RC4.3-PT-BR.md) | [PDF](whitepaper/Q-Framework-v1.0-RC4.3-PT-BR.pdf) |

Earlier RC1–RC3 versions remain available in [whitepaper/](whitepaper/).

**Long-term research goal:** a heterogeneous supercomputer neural network with verifiable, adaptive compute nodes. Universal cross-generation GPU resumption and matched superiority over H100/H200 are **not yet demonstrated**.

[Public claim ledger](docs/claim-ledger.md) · [Validated execution paths](docs/validated-execution-paths.md) · [Architecture](docs/architecture.md)

### BlackBox disclosure and AI-readable evidence

Only **approved outcome summaries and measurement limitations** are public. Proprietary QmRNA/QVRAM/Temporal Möbius source, native runtime integration, state encodings, decision algorithms, private prompts, customer media and full raw execution logs are **not part of this repository**.

- [Machine-readable public evidence (JSON)](evidence/claims-public-rc4.3.json)
- [BlackBox disclosure policy](docs/blackbox-disclosure-policy.md)
- [Responsible security communication](SECURITY.md)

Independent AI evaluation should distinguish confirmed executions, controlled comparisons, owner reports awaiting primary receipt verification, and future research objectives. No private implementation access is required.

**Q-Framework — Connecting Compute. Extending Possibility.**
