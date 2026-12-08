# HAVEFUN Q-Framework × Temporal Möbius

## RC4 / RC5 | From engineering regression to complete video delivery

**Sanitized public research edition | 2026-12-08 | HAVEFUN Research & Engineering**

Public outcome-level adaptation of the 3 December 2026 RC4/RC5 owner review. The original engineering PDF remains private. These RC4 and RC5 labels identify Windows commercialization candidates, not the October research publications RC4.3, RC4.4 and RC4.5.

> Disclosure boundary: This edition reports observable outcomes, hardware class, workload, completion, elapsed time and limitations. Proprietary implementation, control parameters, state protection and verification particulars, private media and original receipts remain restricted. This is not a deployment or reproduction manual for the proprietary runtime and does not guarantee performance.

## 1｜Research positioning

Q-Framework investigates workload feasibility, resource efficiency and computation continuity without increasing physical GPU memory. QmRNA, QVRAM, QSTATIC, QSTATE, QFREEZE, QRebirth, QAnswer and Temporal Möbius are research capability names. Professional emphasizes native computation and reliable delivery; Turbo X1, X2 and X3 explore measurable speed–quality trade-offs. Software does not increase physical memory, bandwidth or arithmetic capacity.

## 2｜Historical eight-step video comparison

The historical November 28–29, 2026 study used 480p portrait 15-second, 24fps video workloads. The eight-step native timings below use No Q R3 (with LowVRAM) as the reference. Ratios divide native elapsed times; they are not end-to-end or equal-perceptual-quality speed guarantees.

| Item | Native time (s) | Time ratio |
| --- | ---: | ---: |
| No Q R3 | 3668.612 | Reference |
| Turbo X1 | 1884.035 | 1.95× |
| Turbo X2 | 1277.996 | 2.87× |
| Turbo X3 | 1206.149 | 3.04× |

A separate four-step study completed the specified video tasks with No Q plus LowVRAM and Turbo X3 in 2295.946 and 922.844 seconds respectively (about 2.49 times the elapsed-time ratio), on distinct physical cards of the same class. This historical, non-synchronous comparison must not be pooled with the eight-step results or attributed causally to a single algorithm.

## 3｜Windows DEV13 GOLD hardware baseline

The December 3, 2026 Windows hardware baseline used one memory-expanded RTX 2080 Ti (approximately 22 GB VRAM, not the factory 11 GB). The table reports completed H3 audiovisual jobs, native elapsed times and delivered media dimensions; it is not a guarantee for every device or mode.

| Item | Delivered workload | Native time (s) | Bounded outcome |
| --- | --- | ---: | --- |
| Professional 480p | 468×832 / 48f / 2s | 488.781 | Completed; no recorded OOM |
| Professional 1080p | 1080×1920 / 48f / 2s | 3033.625 | Completed; no recorded OOM |
| Professional 4K | 2160×3840 / 5f / ~0.21s | 1164.188 | Completed; no recorded OOM |
| Professional 4K Rebirth | 2160×3840 / 5f / ~0.21s | 1752.140 | Completed after controlled OOM recovery |
| Turbo X3 | 468×832 / 360f / 15s | 1174.562 | Completed; no recorded OOM |

Both five-frame 4K results are native high-resolution engineering demonstrations, not long 4K videos and not low-resolution upscales. Structural media completion is distinct from human visual-quality acceptance.

## 4｜RC4/RC5 regression

RC4 passed bounded module regression but failed the short 480p performance acceptance test and was stopped in a controlled manner without a complete video. RC5 repaired the candidate within the existing product architecture and completed native H3 audiovisual outputs of 2 and 15 seconds; neither recorded CUDA OOM. The 15-second RC5 run was 4.094 seconds (about +0.35%) slower than the matched GOLD recipe. The two outputs are not bitwise identical. This is a scoped repair result, not a general speedup across GPUs.

| Item | Delivered workload | Native time (s) | Bounded outcome |
| --- | --- | ---: | --- |
| C5 480p 2 seconds | 468×832 / 48f / 2s | 225.891 | Completed; no recorded OOM |
| C5 480p 15 seconds | 468×832 / 360f / 15s | 1178.656 | Completed; no recorded OOM |

## 5｜Commercialization and platforms

Early Windows installation research completed 1,000 controlled installation/uninstallation transactions, not 1,000 GPU renders. GOLD and C5 successes cover specified real workloads. As of December 8, 2026 the Windows R10 public beta installer is available for download, without Authenticode signing; shared 14-day invitation activation is pending deployment. Model licenses and regional eligibility, clean customer machines and all-mode validation remain separate requirements. macOS uses a native platform implementation with a shared Q product contract, not a copy of the Windows runtime.

## 6｜Evidence and further evaluation

Distinguish actual media delivery, scoped module regression, installed but incomplete execution and future research objectives. Evaluate completion first, then elapsed time, output quality, failure rate and recoverability. External trials must check hardware, model licensing and output conditions. Engineering smoke tests, individual successes and roadmaps cannot become universal guarantees. Complete proprietary evidence remains access-controlled; external review uses approved de-identified outcomes.

## Public sources and further reading

- [RC4.3](../Q-Framework-v1.0-RC4.3-EN.md)
- [RC4.4](../Q-Framework-v1.0-RC4.4-ZH-TW-REVIEW.md)
- [RC4.5](../Q-Framework-v1.0-RC4.5-ZH-TW.md)
- [Public evidence ledger](../../docs/claim-ledger.md)
- [BlackBox disclosure policy](../../docs/blackbox-disclosure-policy.md)
- [Windows beta application](../../docs/windows-beta-application.md)

**HAVEFUN Q-Framework × Temporal Möbius — Beyond OOM. Beyond Hardware. Beyond Boundaries.**
