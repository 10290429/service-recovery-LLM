# 知識庫維護日誌 (Wiki Log)

> 本檔案採唯附加（append-only）時序紀錄，追蹤所有 `ingest`、`query`、`lint` 與 `slides` 操作。每筆紀錄標題統一使用 `## [YYYY-MM-DD] <action> | <summary>` 格式以利檢索。

## [2026-11-29] init | 初始化服務補救 LLM Wiki 知識庫
- 建立 `AGENTS.md` 規範文件，定義目錄邊界（保護 `assets/` 與唯讀 `raw/papers/`）、標準 Markdown 相對路徑連結、繁體中文搭配英文關鍵術語與標準 LaTeX 數學式規則。
- 建立初始目錄結構：`raw/papers/`、`wiki/papers/`、`wiki/concepts/`、`wiki/syntheses/`、`slides/`，以及 `wiki/index.md` 與 `wiki/log.md`。

## [2026-11-29] ingest | VanVaerenbergh2019-ServiceRecoveryJourney
- 新增論文頁：[VanVaerenbergh2019-ServiceRecoveryJourney.md](papers/VanVaerenbergh2019-ServiceRecoveryJourney.md)（來自對話提供 PDF）。
- 更新 [index.md](index.md)：收錄論文數更新為 1 篇，新增 `VanVaerenbergh2019` 條目與候選概念標記（待後續論文達 2 篇門檻時建立獨立 `concepts/` 頁）。

## [2026-11-29] slides | service-recovery-journey.html
- 依據 [VanVaerenbergh2019-ServiceRecoveryJourney.md](papers/VanVaerenbergh2019-ServiceRecoveryJourney.md) 製作研究生教學型可瀏覽 HTML 簡報（共 12 頁）：[service-recovery-journey.html](../slides/service-recovery-journey.html)。
- 涵蓋 SRJ 三階段概念與互動路徑、230 篇文獻結構分布圖表、21 項組織回應互動矩陣、跨階段實證規律、交換理論 vs. 目標理論案例對比、未來研究議程與方法論升級指南。

## [2026-11-29] slides | service-recovery-journey.html (v2 編輯式幾何設計系統)
- 依使用者提供之 HTML 簡報 YAML 規格，更新 [AGENTS.md](../AGENTS.md) 第 7.4 節設計系統。
- 重構 [service-recovery-journey.html](../slides/service-recovery-journey.html)：改採 `1600 × 900` 固定比例縮放畫布、限定九色編輯色票集中於 `:root`、移除漸層／陰影／emoji、將文字與統計集中於 `DECK_DATA` JS 物件，並以 SVG 弧線、圓形節點、大括號、大型引號容器與深色圖表頁重現 `VanVaerenbergh2019` 12 頁教學簡報。

## [2026-11-29] schema | 定案 AGENTS.md 第 7.4 節簡報 Graph 狀態機流程
- 確立 `Collect_Context → Check 1 → Draft_Outline → Check 2 → Human Gate 1 → Draft_Slide_Specs → Check 3 → Build_HTML → Check 4a/(4b) → Human Gate 2 → Sync_Wiki` 之雙關卡與局部頁碼重跑流程。

## [2026-11-29] slides | service-recovery-journey.html (Graph 流程定案首輪產出)
- 依定案之第 7.4 節 Graph 狀態機完成 `Node 1 → Gate 1（12 頁大綱確認）→ Node 3（Check 3 對比度修正）→ Node 4（Check 4a 通過）→ Node 5`。
- 產出／更新檔案：[service-recovery-journey.html](../slides/service-recovery-journey.html)。

## [2026-11-29] ingest | Yu2025-AirlineServiceRecovery
- 新增論文頁：[Yu2025-AirlineServiceRecovery.md](papers/Yu2025-AirlineServiceRecovery.md)（來自對話提供 PDF）。
- 新建概念頁（達 2 篇以上門檻）：[justice-theory.md](concepts/justice-theory.md)、[employee-empowerment.md](concepts/employee-empowerment.md)。
- 回連更新：[VanVaerenbergh2019-ServiceRecoveryJourney.md](papers/VanVaerenbergh2019-ServiceRecoveryJourney.md) 補充概念頁與跨篇連結。
- 更新 [index.md](index.md)：收錄論文數更新為 2 篇、核心概念頁數更新為 2 頁。

## [2026-11-29] slides | yu2025-airline-recovery.html
- 依定案之第 7.4 節 Graph 狀態機完成 [Yu2025-AirlineServiceRecovery.md](papers/Yu2025-AirlineServiceRecovery.md) 12 頁研究生教學型 HTML 簡報（並整合 [justice-theory.md](concepts/justice-theory.md) 與 [employee-empowerment.md](concepts/employee-empowerment.md) 跨篇對照）。
- 產出檔案：[yu2025-airline-recovery.html](../slides/yu2025-airline-recovery.html)。

## [2026-11-30] ingest | Tucker2003-HospitalFailuresLearning
- 新增論文頁：[Tucker2003-HospitalFailuresLearning.md](papers/Tucker2003-HospitalFailuresLearning.md)（來自對話提供 PDF）。
- 更新概念頁：[employee-empowerment.md](concepts/employee-empowerment.md) 新增醫療現場「去主管化授權反而阻礙二階學習」反直覺邊界條件。
- 新建概念頁：[process-recovery-and-learning.md](concepts/process-recovery-and-learning.md)（達 3 篇論文共同討論門檻）。
- 新建綜述頁（達 3 篇子領域門檻）：[organizational-and-multiactor-recovery.md](syntheses/organizational-and-multiactor-recovery.md)，整合 `VanVaerenbergh2019`、`Yu2025` 與 `Tucker2003`。
- 回連更新：[VanVaerenbergh2019-ServiceRecoveryJourney.md](papers/VanVaerenbergh2019-ServiceRecoveryJourney.md)、[Yu2025-AirlineServiceRecovery.md](papers/Yu2025-AirlineServiceRecovery.md) 與 [index.md](index.md)（論文 3 篇、概念 3 頁、綜述 1 頁）。

## [2026-11-30] slides | tucker2003-hospital-learning.html
- 依第 7.4 節 Graph 狀態機完成 [Tucker2003-HospitalFailuresLearning.md](papers/Tucker2003-HospitalFailuresLearning.md) 12 頁研究生教學型 HTML 簡報，並整合 [employee-empowerment.md](concepts/employee-empowerment.md)、[process-recovery-and-learning.md](concepts/process-recovery-and-learning.md) 與 [organizational-and-multiactor-recovery.md](syntheses/organizational-and-multiactor-recovery.md) 的跨篇對照。
- Gate 1 確認 12 頁大綱，Gate 2 省略；Check 3、Check 4a 通過，並以 1600 × 900 實機量測確認 12 頁皆無溢位。
- 產出檔案：[tucker2003-hospital-learning.html](../slides/tucker2003-hospital-learning.html)。
- 待核對：論文頁「每班 33 分鐘約佔 8% 工時」數字不一致（33 / 480 約 6.9%），簡報未採用 8%；`raw/papers/` 尚無 Tucker2003 PDF，第 2、6、7 頁數字依 Wiki 轉述，待對照原文。

## [2026-11-30] ingest | Smith1999-FailureRecoveryModel
- 新增論文頁：[Smith1999-FailureRecoveryModel.md](papers/Smith1999-FailureRecoveryModel.md)，PDF 存入 `raw/papers/Smith1999-FailureRecoveryModel.pdf`。
- 新建概念頁（達 2 篇以上門檻）：[recovery-resource-fit.md](concepts/recovery-resource-fit.md)。
- 更新概念頁：[justice-theory.md](concepts/justice-theory.md) 補入 Smith1999 三維模型證據。

## [2026-11-30] ingest | Tronvoll2019-CoRecovery
- 新增論文頁：[Tronvoll2019-CoRecovery.md](papers/Tronvoll2019-CoRecovery.md)，PDF 存入 `raw/papers/Tronvoll2019-CoRecovery.pdf`。
- 更新概念頁：[employee-empowerment.md](concepts/employee-empowerment.md) 補入 Control（程序與授權）對照與顧客端觀點。
- 更新綜述頁：[organizational-and-multiactor-recovery.md](syntheses/organizational-and-multiactor-recovery.md) 補入顧客端多方共同補救。
- 更新 [index.md](index.md)：論文 5 篇、概念 4 頁、綜述 1 頁。

## [2026-11-30] slides | smith1999-recovery-fit
- 來源頁：papers/Smith1999-FailureRecoveryModel.md、concepts/recovery-resource-fit.md、concepts/justice-theory.md
- 輸出：slides/smith1999-recovery-fit.html（12 頁，Check 4a 靜態掃描與 4b 版面溢出皆通過）
- 待核對：第 8 頁係數取自 Table 5；第 9 頁補償係數取高補償（CPH）；第 10 頁 Table 9 原文擷取有亂碼，已與 Results 文字交叉核對，建議對照原 PDF 再確認。70% 至 95% 不抱怨之數字為作者引用 Harari (1992)。
- 第 11 頁跨篇對照屬綜合推論，待驗證。

## [2026-11-30] slides | tronvoll2019-co-recovery
- 來源頁：papers/Tronvoll2019-CoRecovery.md、concepts/employee-empowerment.md、syntheses/organizational-and-multiactor-recovery.md
- 輸出：slides/tronvoll2019-co-recovery.html（12 頁，Check 4a 與 4b 皆通過）
- 待核對：第 9、10 頁為作者論述的簡化重繪，並非原圖；第 8 頁語錄為轉述；第 11 頁跨篇對照屬綜合推論，待驗證。

## [2026-11-30] slides | service-recovery-wiki-synthesis
- 來源：整個 wiki（index、5 篇 papers、4 個 concepts、1 篇 syntheses），非單篇簡報
- 輸出：slides/service-recovery-wiki-synthesis.html（12 頁，Check 4a 與 4b 通過）
- 待核對：第 3 頁論文位置為依資料視角的歸類；第 9 頁為 Tucker2003 因果圖簡化重繪；第 6、8、11 頁含綜合推論，待驗證。未引用 Tucker2003 的 33 分鐘約 8% 工時與 256,000 美元估算，因 wiki 內數字尚待核對。
- 提醒：index.md 候選概念仍列 co-recovery，已有 Tronvoll2019 一篇，待第二篇實質對照後再升格。

## [2026-11-30] lint | AGENTS.md 7.4 簡報流程改版
- 簡報單位由單篇論文改為主題或整個 Wiki（deck_scope：wiki-wide、topic-slice、single-paper）。
- 新增 Build_Evidence_Map 與 Impact_Scan 節點；Check 1 改為覆蓋全部論文與概念；Check 4b 預設執行。
- index.md 新增簡報登錄區段；7.1 Ingest 新增簡報影響提示。舊版規範備份於 AGENTS.before-wiki-deck.md。

## [2026-11-30] lint | Impact_Scan 首次執行與流程調整
- Impact_Scan：service-recovery-wiki-synthesis 的 wikiSnapshot 與 wiki/papers 比對，5 篇皆已納入，受影響頁面 0，不需更新。
- 7.1 Ingest 改為自動執行簡報更新（wiki-wide 與相關 topic-slice）；single-paper 簡報不自動更新。
- Check 4a 新增禁用詞與句型掃描；Check 3 新增圖解節點與箭頭對照來源頁的檢查。

## [2026-11-30] lint | Check 4b 擴充
- 新增 SVG 超出 viewBox、SVG 文字寬於色塊、版面過空三項量測。整合簡報首次量測抓到 4 筆（第 2、6、8 頁過空，第 9 頁符號貼邊），已修正並重測全數通過。
- 舊簡報重測：tronvoll2019 第 11 頁過空（276 px）、tucker2003 第 8 頁符號貼邊，尚未修正，待下次局部重跑。
