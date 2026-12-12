# HAVEFUN Q-Framework × Temporal Möbius

## DEV13 C4／C5｜可恢復運算、效能與品質的實證

**去機密公開研究版｜2026-12-08｜HAVEFUN Research & Engineering**

依 2026-12-03 DEV13 C4／C5 第二次審閱修訂稿整理，延續 RC4／RC5 的實測並加入畫質、故障恢復及證據界線。DEV13-C4、C5 是原商品化 RC4、RC5 的文件別名。不是另一批重複計算的成績。

> 公開界線：本文件以可觀察結果為主，保留硬體類別、工作負載、完成狀態、耗時及限制。原始實作、運算控制參數、狀態保存與驗證細節、私有素材及收據不公開。這不是重現專有運算流程的操作手冊，也不是效能保證。

## 1｜研究定位

Q-Framework 探索如何在不增加 GPU 物理顯存的前提下，提高 AI 工作的可完成性、資源效率及運算延續性。QmRNA、QVRAM、QSTATIC、QSTATE、QFREEZE、QRebirth、QAnswer 與 Temporal Möbius 是研究能力名稱。Professional 著重原生運算與可靠交付；Turbo X1、X2、X3 探索可測量的速度與品質取捨。軟體不會增加實體記憶體、頻寬或算力。

## 1.1｜企業級 AI 工作站採購的盲點：VRAM 不是備援卡的加法（2026-12-12 增補）

對考慮 RTX PRO 6000 Blackwell（96GB GDDR7 ECC）及更高階 GPU 的採購者，必須區分實體顯存總量、單一工作可用顯存與故障備援容量。更大容量、頻寬與 ECC 有其價值，但企業級硬體不代表不會 OOM（Out of Memory）。

| 採購情境（概念例，非特定客戶配置） | 實際限制 |
| --- | --- |
| 一張 96GB 工作卡＋一張 96GB 專用備援卡 | 192GB 是安裝總量；若模型完整駐留於一張卡，單一工作仍受該卡可用容量限制。備援切換不會自動擴大模型容量。 |
| 四張獨立 96GB 卡 | 合計 384GB，不代表單一工作自動取得 384GB；獨立副本或待命卡不是模型切分。 |
| 假設模型權重 120GB | 若要求完整單卡駐留，任何一張 96GB 卡都無法容納；改用同容量備援卡仍然不足。 |

即使權重低於 96GB，運算還需中間張量、KV Cache（如適用）、工作區及其他程序的顯存；峰值配置仍可能失敗。Time slicing 分享執行時間，不會自動合併 VRAM；NVIDIA GPU Operator 的時分共享副本本身亦不具記憶體或故障隔離。Tensor/Pipeline Parallelism、模型切分、量化與 CPU/SSD offload 是不同的既有技術，可在受支援情境擴大可執行模型範圍，但有通訊、頻寬、延遲或品質等取捨。

**Q 系列不是低階 GPU 專用的補救工具，也不是高階 GPU 的替代品，而是跨硬體級距的互補協作層。** 從入門顯卡、專業工作站到企業級叢集，QVRAM 研究以受控記憶體使用與運算狀態治理降低同時駐留需求；QFREEZE、QSTATE、QRebirth 研究保存與恢復有效進度。其設計可與受支援的高階硬體及既有調度、備援架構協作，目標是擴大可執行工作範圍、提高有效產出、延長硬體使用價值，並改善每單位成功運算的成本效益。這不是增加實體 VRAM，也不是所有硬體與模型的相容性或效能保證。

下文 DEV13 GOLD 的單卡原生 4K 五幀及受控 OOM 後完成案例提供限定實機證據，尚未證明 RTX PRO 6000 或所有企業模型上具有相同效益。採購驗收應固定模型、精度、上下文或解析度、併發量，比較峰值記憶體、完整交付率、OOM、恢復時間、吞吐量、延遲及每個成功工作的總成本（含硬體、電力及軟體）。同 SLA 下驗證專用容量緩衝是否能減少；真正硬體故障仍需健康 GPU 或節點承接。不宣稱四張備援卡必能全部釋放。

**備援保障可用性；記憶體治理擴大可執行範圍。硬體越進步，越值得讓資源治理共同演進。**

**同機雙卡實例（2026-11-28）：** HAVEFUN 在同一工作站上使用兩張各擴充至 22GB 的 RTX 2080 Ti，各自執行獨立 H3 任務。一個採 Q Professional，另一個採既有 LowVRAM 基準，兩項工作約有 61 分鐘重疊，均完成各自的 468×832、15 秒、360 幀影片。兩張卡皆為工作卡，沒有專用待命卡、沒有把 22GB＋22GB 當成單一 44GB 顯存池，也不是故障切換。這證明該測試配置下同機獨立並行可行，不等於已驗證雙卡同時啟用 Q 的所有商品模式；同機仍共享主機資源，須按工作負載驗收。

[NVIDIA RTX PRO 6000 Blackwell](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/) · [NVIDIA GPU time-slicing](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-sharing.html) · [Hugging Face Accelerate: large-model placement and offload](https://huggingface.co/docs/accelerate/concept_guides/big_model_inference)

## 2｜歷史八步影片比較

2026-11-28 至 29 的歷史 480p、9:16、15 秒、24fps 影音研究，八步原生耗時如下。以 No Q R3（含 LowVRAM）為參考；耗時比是原生時間相除，而不是端到端或相同感知品質的加速保證。

| 項目 | 原生耗時（秒） | 耗時比 |
| --- | ---: | ---: |
| No Q R3 | 3668.612 | 參考 |
| Turbo X1 | 1884.035 | 1.95× |
| Turbo X2 | 1277.996 | 2.87× |
| Turbo X3 | 1206.149 | 3.04× |

另有四步研究，在兩張同類但不同實體卡上完成 No Q 加 LowVRAM 與 Turbo X3 的指定影音工作，分別 2295.946 秒及 922.844 秒（約 2.49 倍耗時比）。這是歷史跨卡、非同步對照，不應與八步表混算或視為單一演算法的因果證據。

## 3｜Windows DEV13 GOLD 實機母本

2026-12-03 的 Windows 實機母本使用單張記憶體擴充 RTX 2080 Ti（約 22GB VRAM，非原廠 11GB）。下面列的是實際完成的 H3 影音工作、原生耗時及交付規格，不是全部裝置、全部模式的保證。

| 項目 | 交付規格 | 原生耗時（秒） | 限定結果 |
| --- | --- | ---: | --- |
| Professional 480p | 468×832 / 48f / 2s | 488.781 | 完成；零記錄 OOM |
| Professional 1080p | 1080×1920 / 48f / 2s | 3033.625 | 完成；零記錄 OOM |
| Professional 4K | 2160×3840 / 5f / ~0.21s | 1164.188 | 完成；零記錄 OOM |
| Professional 4K 重生 | 2160×3840 / 5f / ~0.21s | 1752.140 | 完成；受控 OOM 後恢復 |
| Turbo X3 | 468×832 / 360f / 15s | 1174.562 | 完成；零記錄 OOM |

兩個 4K 五幀結果都是原生高解析度工程驗證，不是 4K 長片，也不是由 480p 或 1080p 升頻冒充。成片結構完整不代表人工畫質已驗收。

## 4｜RC4／RC5 回歸

RC4 的隔離模組回歸通過，但 480p 短片實測效能不合格，受控停止，沒有完整成片。RC5 沿相同產品架構完成修正，實際生成 2 秒及 15 秒原生 H3 影音；兩案均無記錄 CUDA OOM。15 秒 RC5 與 GOLD 同配方耗時相差 4.094 秒（約 +0.35%），兩份輸出不是逐位元相同。這是修復成功的範圍，不是對所有 GPU 的一般提速。

| 項目 | 交付規格 | 原生耗時（秒） | 限定結果 |
| --- | --- | ---: | --- |
| C5 480p 2 秒 | 468×832 / 48f / 2s | 225.891 | 完成；零記錄 OOM |
| C5 480p 15 秒 | 468×832 / 360f / 15s | 1178.656 | 完成；零記錄 OOM |

## 5｜品質與可比性

同 Seed 的歷史 480p／15 秒 No Q 與 X3 原片，360 幀的灰階 pooled PSNR 為 14.99 dB，平均 SSIM 0.6856。這兩個數值反映像素與結構的差異，不是畫質下降百分比。歷史組跨不同實體卡、No Q 有 LowVRAM，並非 C5 的同卡品質回歸。獨立盲測尚未完成；不得宣稱 Turbo 與 Professional 畫質相同。

## 6｜恢復與可靠性

GOLD 的 4K 五幀受控真 CUDA OOM 案例，於同一任務恢復後完成原生影音。較早的 4K 56 幀控制對照，No Q 路徑真 OOM、另一路徑有受控恢復證據，但未完成整段影片。另有同一卡 1080p 15 秒 No Q 真 OOM 與 Professional 1080p 2 秒成功，負載不同，不能當同條件 A/B。更強的同任務主張仍缺原始收據。PRE-OOM 保護與真正 CUDA OOM 是不同事件；受控重生也不等於任意故障或未保存進度均可恢復。

## 7｜商品化與跨平台

Windows 早期安裝研究完成 1,000 次受控安卸交易，這不是 1,000 次 GPU 成片。GOLD 與 C5 成功範圍為指定真實工作。2026-12-08 Windows R10 公開測試版安裝檔已提供下載，尚未 Authenticode 簽章；14 天共用邀請啟用仍待正式部署。模型授權與適用地區、客戶乾淨機及各模式驗收須分別確認。macOS 採原生平台實作，共用 Q 產品契約而非照搬 Windows 執行環境。

## 8｜證據與後續驗收

實機成片、限定模組回歸、已安裝但未完整執行、未來研究目標應分級。優先驗收工作是否完成，其次才是耗時、輸出品質、故障率與可恢復性。外部測試須核對硬體、模型授權與輸出條件；不能將工程煙測、單次成功或原始研究計畫推廣成普遍保證。完整專有證據保留在受控環境；外部審查以核准的去識別結果為限。

## 公開來源與延伸閱讀

- [RC4.3](../Q-Framework-v1.0-RC4.3-EN.md)
- [RC4.4](../Q-Framework-v1.0-RC4.4-ZH-TW-REVIEW.md)
- [RC4.5](../Q-Framework-v1.0-RC4.5-ZH-TW.md)
- [Public evidence ledger](../../docs/claim-ledger.md)
- [BlackBox disclosure policy](../../docs/blackbox-disclosure-policy.md)
- [Windows beta application](../../docs/windows-beta-application.md)

**HAVEFUN Q-Framework × Temporal Möbius — Beyond OOM. Beyond Hardware. Beyond Boundaries.**
