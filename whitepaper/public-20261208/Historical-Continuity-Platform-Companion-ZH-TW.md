# HAVEFUN Q-Framework × Temporal Möbius

## 歷史白皮書與跨平台研究補編｜RC1–RC4.5、Möbius、macOS

**去機密公開研究版｜2026-12-08｜HAVEFUN Research & Engineering**

本補編提供歷史公開白皮書的六語言結果級導讀及後續研究狀態，不是原歷史全文的逐字翻譯。原出版檔保留；依現行 BlackBox 政策不重刊較早版本中的受限資料。

> 公開界線：本文件以可觀察結果為主，保留硬體類別、工作負載、完成狀態、耗時及限制。原始實作、運算控制參數、狀態保存與驗證細節、私有素材及收據不公開。這不是重現專有運算流程的操作手冊，也不是效能保證。

## 1｜研究定位

Q-Framework 探索如何在不增加 GPU 物理顯存的前提下，提高 AI 工作的可完成性、資源效率及運算延續性。QmRNA、QVRAM、QSTATIC、QSTATE、QFREEZE、QRebirth、QAnswer 與 Temporal Möbius 是研究能力名稱。Professional 著重原生運算與可靠交付；Turbo X1、X2、X3 探索可測量的速度與品質取捨。軟體不會增加實體記憶體、頻寬或算力。

## 2｜歷史白皮書導讀

RC1–RC3 是異質運算的早期公開概述（既有同語言 Markdown 內容相同，分版 PDF 留存）。RC4.3 將單卡 H3 與多卡成果分開：記憶體擴充 RTX 2080 Ti 的 15 秒分段交付，曾有九次 CUDA OOM 並重試；另一個 1080p 5 秒、120 幀交付在原生高解析度分段後裁切、修剪，未升頻，耗時 1 小時 39 分 16 秒且該次零 CUDA OOM。四張獨立 GPU 協作及 CPU 剪輯的 480p 15 秒影片端到端 14 分 37 秒；不是單卡一次採樣，也不是一顆合併顯存的 GPU。RC4.4 為高解析度 OOM 觀測審閱稿，觀測不等於成片；RC4.5 為發明者研究願景及已有原生 4K 輸出成果，依後續證據明確區分最小工程片與長片。

## 3｜Temporal Möbius 與跨 GPU 恢復

Temporal Möbius 的異質運算研究已在限定跨設備數值實驗、多 GPU 影音工作及斷電事件後的原生 H3 恢復中取得成果。恢復後原生運算成功重新執行；獨立的受控接續比較曾與參考結果一致。不同實驗不能混為一個完整的任務。跨任何硬體、模型與故障的自動恢復，或全球設備的通用自主運算網路，仍是研究方向而非已部署的能力。

## 4｜Mac 原生研究與目前產品狀態

Apple Silicon 與 Intel Mac 採各自平台適配。既有 M1 16GB、M2 8GB 各完成 480p 15 秒有聲原生 H3 工程影片；該批是較早四步 LoRA 配方，不能當 Windows R10 八步 Q 工作流已移植。M1／M2 已通過同一 ARM64 原生 Metal 候選元件的限定真權重頁數值驗證；不代表完整矩陣、FFN、Q 接線或端到端加速已完成。Mac DMG、Intel 適配、正式簽章、公證及全功能驗收仍在開發。M2 8GB 上另有 Qwen2.5-14B 量化模型簡單問答成功研究；不是長文、通用模型或倍率保證。

## 5｜商品化與跨平台

Windows 早期安裝研究完成 1,000 次受控安卸交易，這不是 1,000 次 GPU 成片。GOLD 與 C5 成功範圍為指定真實工作。2026-12-08 Windows R10 公開測試版安裝檔已提供下載，尚未 Authenticode 簽章；14 天共用邀請啟用仍待正式部署。模型授權與適用地區、客戶乾淨機及各模式驗收須分別確認。macOS 採原生平台實作，共用 Q 產品契約而非照搬 Windows 執行環境。

## 6｜證據與後續驗收

實機成片、限定模組回歸、已安裝但未完整執行、未來研究目標應分級。優先驗收工作是否完成，其次才是耗時、輸出品質、故障率與可恢復性。外部測試須核對硬體、模型授權與輸出條件；不能將工程煙測、單次成功或原始研究計畫推廣成普遍保證。完整專有證據保留在受控環境；外部審查以核准的去識別結果為限。

## 公開來源與延伸閱讀

- [RC4.3](../Q-Framework-v1.0-RC4.3-EN.md)
- [RC4.4](../Q-Framework-v1.0-RC4.4-ZH-TW-REVIEW.md)
- [RC4.5](../Q-Framework-v1.0-RC4.5-ZH-TW.md)
- [Public evidence ledger](../../docs/claim-ledger.md)
- [BlackBox disclosure policy](../../docs/blackbox-disclosure-policy.md)
- [Windows beta application](../../docs/windows-beta-application.md)

**HAVEFUN Q-Framework × Temporal Möbius — Beyond OOM. Beyond Hardware. Beyond Boundaries.**
