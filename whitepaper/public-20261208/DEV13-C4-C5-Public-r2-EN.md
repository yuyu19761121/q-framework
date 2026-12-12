# HAVEFUN Q-Framework × Temporal Möbius

## DEV13 C4 / C5 | Evidence for computation continuity, performance and quality

**Sanitized public research edition | 2026-12-08 | HAVEFUN Research & Engineering**

Public adaptation of the revised 3 December 2026 DEV13 C4/C5 owner review, extending the RC4/RC5 record with quality comparisons, recovery and evidence boundaries. DEV13-C4 and C5 are documentary aliases for commercialization RC4 and RC5, not additional independent experiments.

> Disclosure boundary: This edition reports observable outcomes, hardware class, workload, completion, elapsed time and limitations. Proprietary implementation, control parameters, state protection and verification particulars, private media and original receipts remain restricted. This is not a deployment or reproduction manual for the proprietary runtime and does not guarantee performance.

## 1｜Research positioning

Q-Framework investigates workload feasibility, resource efficiency and computation continuity without increasing physical GPU memory. QmRNA, QVRAM, QSTATIC, QSTATE, QFREEZE, QRebirth, QAnswer and Temporal Möbius are research capability names. Professional emphasizes native computation and reliable delivery; Turbo X1, X2 and X3 explore measurable speed–quality trade-offs. Software does not increase physical memory, bandwidth or arithmetic capacity.

## 1.1 | Enterprise AI workstation procurement: standby VRAM is not additive (2026-12-12 supplement)

For buyers considering RTX PRO 6000 Blackwell (96 GB GDDR7 ECC) or higher-tier GPUs, distinguish installed VRAM, memory accessible to one workload, and failover capacity. More memory, bandwidth and ECC are valuable; they do not guarantee freedom from out-of-memory (OOM) failures.

| Illustrative configuration | What it actually means |
| --- | --- |
| One 96 GB active GPU + one 96 GB dedicated standby | 192 GB installed; a fully resident single-device job remains limited by one card's available capacity. |
| Four independent 96 GB GPUs | 384 GB installed does not automatically give one job 384 GB. Replicas and standby cards are not model sharding. |
| Hypothetical 120 GB model weights | Full residency on any one 96 GB card is impossible; moving to an identical standby does not resolve the capacity shortfall. |

Weights smaller than a card's capacity still require room for intermediate tensors, KV cache where applicable, workspaces and other allocations. Time slicing shares execution time rather than pooling VRAM; NVIDIA GPU Operator time-sliced replicas provide neither memory nor fault isolation. Tensor/pipeline parallelism, model sharding, quantization and CPU/SSD offload are distinct established approaches, with communication, bandwidth, latency or quality trade-offs.

### Q Series: Get more from every tier of hardware

Q Series is not a remedy just for entry-level GPUs, nor is it intended to replace high-end GPUs. It is a software collaboration layer that can be used alongside hardware ranging from entry-level GPUs and professional workstations to enterprise clusters.

- QVRAM: Controls VRAM usage and reduces the amount of memory that needs to be occupied at the same time.
- QFREEZE, QSTATE, QRebirth: Preserve computation progress so work can resume after an interruption without starting over.

Q Series can work with supported high-end hardware and existing scheduling and redundancy architectures. The goal is to let the same hardware run more types of workloads, complete more tasks, remain useful for longer, and reduce the cost of each successful computation.

Q Series does not increase physical VRAM, guarantee support for every hardware configuration or model, or guarantee improved performance in all situations.

### Real-world test: Two GPUs working concurrently in one workstation

On November 28, 2026, we used two RTX 2080 Ti GPUs, each expanded to 22 GB, in the same workstation to execute two independent H3 video tasks:

- One GPU used Q Professional.
- The other used the original LowVRAM mode as a baseline.

The two tasks overlapped for approximately 61 minutes, and each completed a 468×832, 15-second, 360-frame video.

The conditions of this test were:

- Both GPUs were working; neither was a standby card.
- Their VRAM was not combined into a single 44 GB pool.
- This was not a failover test.

This demonstrates that the two GPUs in the same machine can execute independent tasks concurrently in this configuration. It does not establish that all Q modes have been validated on both GPUs at the same time. The CPU, system memory and other host resources remain shared, so actual results must be tested for the intended workload.

### Enterprise adoption: Validate with data

The DEV13 GOLD records below include a single-GPU native 4K five-frame test and a case in which a task completed after a controlled OOM. These are real hardware results under specific conditions and have not yet been validated on the RTX PRO 6000 or across various enterprise models.

For enterprise evaluation, we recommend holding the model, precision, context length or resolution, and number of concurrent tasks constant, then comparing:

- Peak VRAM usage
- Full task completion rate and number of OOM events
- Recovery time
- Throughput and latency
- Total cost per successful task (including hardware, electricity and software)

Enterprises can also test whether dedicated spare capacity can be reduced while maintaining the same service level (SLA). Actual hardware failures still require a healthy GPU or node to take over, and we do not guarantee that all reserved standby GPUs can be freed.

[NVIDIA RTX PRO 6000 Blackwell](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/) · [NVIDIA GPU time-slicing](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-sharing.html) · [Hugging Face Accelerate: big-model inference](https://huggingface.co/docs/accelerate/concept_guides/big_model_inference)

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

## 5｜Quality and comparability

The historical same-seed 480p/15-second No Q and X3 outputs had pooled grayscale PSNR of 14.99 dB and mean SSIM of 0.6856 across 360 frames. These quantify pixel and structural differences, not a percentage loss of perceived quality. The comparison used distinct physical cards, and No Q used LowVRAM; it is not a same-card C5 quality regression. Independent blind evaluation is pending; Turbo and Professional quality cannot be declared identical.

## 6｜Recovery and reliability

The GOLD five-frame 4K controlled real CUDA OOM case completed native audiovisual delivery after recovery within the same job. In an earlier 56-frame 4K comparison, the No Q route had a real OOM and the other route demonstrated controlled recovery, but did not complete the full video. A same-card 1080p 15-second No Q OOM and a successful Professional 1080p 2-second job are different workloads, not matched A/B evidence. Stronger same-job claims await primary records. PRE-OOM protection is distinct from CUDA OOM, and controlled recovery does not prove arbitrary failures or unsaved work can always be recovered.

## 7｜Commercialization and platforms

Early Windows installation research completed 1,000 controlled installation/uninstallation transactions, not 1,000 GPU renders. GOLD and C5 successes cover specified real workloads. As of December 8, 2026 the Windows R10 public beta installer is available for download, without Authenticode signing; shared 14-day invitation activation is pending deployment. Model licenses and regional eligibility, clean customer machines and all-mode validation remain separate requirements. macOS uses a native platform implementation with a shared Q product contract, not a copy of the Windows runtime.

## 8｜Evidence and further evaluation

Distinguish actual media delivery, scoped module regression, installed but incomplete execution and future research objectives. Evaluate completion first, then elapsed time, output quality, failure rate and recoverability. External trials must check hardware, model licensing and output conditions. Engineering smoke tests, individual successes and roadmaps cannot become universal guarantees. Complete proprietary evidence remains access-controlled; external review uses approved de-identified outcomes.

## Public sources and further reading

- [RC4.3](../Q-Framework-v1.0-RC4.3-EN.md)
- [RC4.4](../Q-Framework-v1.0-RC4.4-ZH-TW-REVIEW.md)
- [RC4.5](../Q-Framework-v1.0-RC4.5-ZH-TW.md)
- [Public evidence ledger](../../docs/claim-ledger.md)
- [BlackBox disclosure policy](../../docs/blackbox-disclosure-policy.md)
- [Windows beta application](../../docs/windows-beta-application.md)

**HAVEFUN Q-Framework × Temporal Möbius — Beyond OOM. Beyond Hardware. Beyond Boundaries.**
