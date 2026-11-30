# AGENTS.md — 服務補救論文 LLM Wiki 知識庫規範

本文件定義此專案中 AI Agent 維護「服務補救（Service Recovery）學術論文 LLM Wiki 知識庫」與產出「研究生教學型 HTML 簡報」的結構、格式、命名規則與工作流程。

---

## 1. 專案目標與受眾定位

- **核心定位**：持續運作、可無限擴增的服務補救（Service Recovery）學術文獻 LLM Wiki。不限特定子題，凡與服務失誤（Service Failure）、服務補救（Service Recovery）及其延伸機制（如 AI/機器人客服補救、公平理論、補救悖論、顧客寬恕、情緒與歸因機制等）相關之論文皆可收錄。
- **知識複利原則**：知識庫為單一事實來源（Single Source of Truth）。每加入一篇新論文或產出深度比較，都要主動更新跨頁面連結、修訂既有概念頁並記錄邊界條件，而非每次查詢都重新閱讀原始 PDF。
- **下游產出與受眾**：知識庫同時服務於製作可實際瀏覽的**教學型 HTML 簡報**，目標受眾為**研究生**。內容必須兼具**學術嚴謹度**（理論推導、實驗/實證設計、數學或計量模型、統計結果與研究缺口）與**教學可讀性**（白話核心洞見、情境案例、機制圖解）。

---

## 2. 目錄結構與權限邊界

```text
.
├── AGENTS.md                 # 本規範文件（Schema）
├── assets/                   # [保護區 / Read-only] HTML 簡報用圖貼素材
├── raw/                      # [唯讀原始資料區]
│   └── papers/               # 原始論文 PDF 存放處
├── wiki/                     # [Agent 維護區] 知識庫本體
│   ├── index.md              # 內容導覽目錄（依分類與子領域索引）
│   ├── log.md                # 唯附加（append-only）時序操作紀錄
│   ├── papers/               # 單篇論文精華筆記
│   ├── concepts/             # 核心理論、構念與跨論文機制頁
│   └── syntheses/            # 跨論文比較、子領域綜述、研究缺口與簡報大綱
└── slides/                   # [簡報產出區] 教學型可瀏覽 HTML 簡報
```

### 權限邊界規則
1. **`assets/`（嚴格保護）**：僅供後續製作 HTML 簡報時讀取引用。在執行 `Ingest`、`Query`、`Lint` 時**完全忽略**此目錄——不可當作論文來源吸收，也**不可修改、移動、重新命名或刪除**內部任何檔案。
2. **`raw/papers/`（唯讀來源）**：存放原始論文 PDF。不可修改或覆寫既有 PDF 的內容。
   - 若使用者於對話提供 PDF 或指定本地檔案，將其存入 `raw/papers/`。
   - 若使用者提供 arXiv 或可公開存取的論文連結，下載該 PDF 存入 `raw/papers/` 後再執行 `Ingest`。若遇付費牆或無法下載，應明確回報並請使用者提供 PDF，不可憑摘要或推測撰寫論文筆記。
3. **`wiki/`（Agent 完全維護）**：所有筆記、索引、紀錄與交叉連結均由 Agent 建立與更新。
4. **`slides/`（簡報輸出區）**：從 `wiki/` 萃取內容並搭配 `assets/` 生成可瀏覽的教學型 HTML 簡報。

---

## 3. 語言、格式與數學規範

1. **語言風格**：
   - 使用**繁體中文（台灣習慣用語）**撰寫所有說明與分析內文。
   - 關鍵技術／學術術語、理論名稱、構念、模型名稱、評估指標與論文標題**保留英文原文**，採「中文 (English Term)」或直接保留英文術語（例如：`服務補救悖論 (Service Recovery Paradox, SRP)`、`Justice Theory`、`Self-Attention`、`Ablation Study`）。
2. **連結語法（標準 Markdown 相容）**：
   - 一律使用**標準 Markdown 相對路徑連結**，例如：`[公平理論 (Justice Theory)](../concepts/justice-theory.md)`。
   - **禁止使用** Obsidian 專屬 `[[Wikilink]]` 與 Dataview 語法，確保在一般 Markdown 編輯器、IDE、GitHub 及 HTML 轉譯流程皆可正常解析。
3. **數學推導、模型與演算法保留**：
   - 若論文包含關鍵數學推導、計量／迴歸模型、SEM 結構方程式、效用函數、Loss Function 或演算法虛擬碼，必須完整保留，不可過度簡化省略。
   - 數學式一律使用標準 LaTeX：行內公式使用 `$...$`，獨立區塊公式使用 `$$...$$`。
4. **YAML Frontmatter**：
   - 所有 `wiki/papers/`、`wiki/concepts/`、`wiki/syntheses/` 頁面開頭均需包含簡潔 YAML Frontmatter，方便分類與程式化檢索。

---

## 4. 檔案命名規則

- **`raw/papers/`**：保留使用者提供的原始檔名或下載時使用清晰檔名（建議 `<FirstAuthorSurname><Year>-<ShortTitle>.pdf`）；不可變更已存在的原始檔名。
- **`wiki/papers/`（選項 A：簡潔代號＋簡稱）**：
  - 格式：`<FirstAuthorSurname><Year>-<ShortTitle>.md`（PascalCase／簡短英文關鍵字）。
  - 範例：`Smith1999-JusticeRecovery.md`、`Choi2021-RobotRecovery.md`、`Vaswani2017-Transformer.md`。
  - 同作者同年多篇時，於年份後加小寫字母或微調簡稱區分（如 `Smith2023a-ChatbotApology.md`）。
- **`wiki/concepts/`（英文標準術語 kebab-case）**：
  - 格式：`<english-term-kebab-case>.md`（全小寫英文＋連字號）。
  - 範例：`justice-theory.md`、`service-recovery-paradox.md`、`customer-forgiveness.md`、`attribution-theory.md`。
  - 頁面 `#` 一級標題採用 `# 中文名稱 (English Term)`，避免中譯名稱不同造成重複建頁。
- **`wiki/syntheses/`（英文專題名稱 kebab-case）**：
  - 格式：`<topic-kebab-case>.md`。
  - 範例：`ai-vs-human-recovery.md`、`srp-boundary-conditions.md`、`teaching-storyline.md`。
- **`slides/`**：
  - 格式：`<deck-name>.html`（例如 `slides/index.html`、`slides/ai-service-recovery.html`）。

---

## 5. 頁面模板與建頁門檻

### 5.1 單篇論文頁（`wiki/papers/<FirstAuthorSurname><Year>-<ShortTitle>.md`）

每篇論文建立一頁，須包含以下結構：

```markdown
---
title: "<完整論文英文標題>"
type: paper
cite_key: "<FirstAuthorSurname><Year>"
authors: ["Author 1", "Author 2"]
year: 2024
venue: "<Journal or Conference>"
subtopics: ["<subtopic-tag-1>", "<subtopic-tag-2>"]
theories: ["<Theory 1>", "<Theory 2>"]
methods: ["<Experiment / Survey / Econometric / Simulation>"]
raw_pdf: "../../raw/papers/<filename>.pdf"
updated: YYYY-MM-DD
---

# <FirstAuthorSurname><Year>: <中文簡稱> (<完整英文標題>)

## 一句話白話核心 (Plain-Language Takeaway)
> 用研究生一聽就懂的語言，總結這篇論文解決了什麼問題、核心發現是什麼。

## 基本資料與研究脈絡
- **引用資訊**：...
- **研究問題 (Research Questions)**：...
- **情境與產業背景**：...

## 理論架構、模型與數學推導
- **核心理論基礎**：連向 `../concepts/...`
- **變數關係與假設**：（自變數 IV、中介 Mediator、調節 Moderator、依變數 DV）
- **概念模型圖**：（使用 Mermaid `flowchart LR` 或 `graph LR` 視覺化路徑）
- **關鍵數學式／模型／演算法**：（若有迴歸式、效用函數、SEM、Loss Function 或虛擬碼，以 `$...$` / `$$...$$` 完整保留）

## 研究方法與實驗設計
- **方法與樣本**：...
- **實驗情境／操作化與指標**：（保留關鍵構念量表來源、指標名稱與操弄方式）

## 核心發現與假設檢定結果
- 逐條列出主要發現，明確區分**成立（Supported）**與**不成立／不顯著（Not Supported）**的假設與關鍵數據。

## 邊界條件與研究限制 (Boundary Conditions & Limitations)
- 何時有效、何時失效或反轉？作者自陳與方法論限制為何？

## 研究生教學重點與研究缺口 (Teaching Notes & Research Gaps)
- **教學切入點與情境故事**：可直接放入教學簡報的案例或對比亮點。
- **可延伸的研究缺口 (Research Gaps)**：...

## 相關連結
- 相關概念與綜述頁的標準 Markdown 連結。
```

### 5.2 概念頁（`wiki/concepts/<english-term>.md`）

- **建頁門檻**：當某個理論、構念、效果或機制在 **2 篇以上**論文中被討論（或為服務補救基礎核心理論）時，獨立建立概念頁；僅單篇短暫提及者先保留於該論文頁中，避免過度碎片化。
- **必含區塊**：
  1. YAML Frontmatter（`type: concept`、`subtopics`、`updated`）
  2. 核心定義（繁體中文解釋＋英文原文定義／維度拆解）
  3. 理論機制或數學／模型表示（含 Mermaid 機制圖與必要的 LaTeX 公式）
  4. **跨論文實證對照表**：列出各論文在該概念下的發現、情境與差異
  5. **矛盾點與邊界條件**：說明不同研究為何得出不同結論
  6. 教學範例與常見迷思（供研究生簡報使用）
  7. 相關論文與綜述連結

### 5.3 綜述頁（`wiki/syntheses/<topic>.md`）

- **觸發門檻**：
  1. 當某個 `subtopic` 累積達 **3 篇以上**論文時，自動建立或更新該子領域的總覽頁（如 `ai-service-recovery-overview.md`）。
  2. 當對話 `Query` 產出有價值的跨論文比較表、論點演進或簡報教學大綱時，沉澱至此目錄。

---

## 6. 學術嚴謹度與防幻覺護欄

1. **嚴格溯源（Strict Attribution）**：所有實證數據、顯著性結論、樣本數與研究情境都必須標註出處（如 `[Choi2021-RobotRecovery](../papers/Choi2021-RobotRecovery.md)`），禁止無出處的概括宣稱。
2. **禁止抹平矛盾（Preserve Contradictions & Boundary Conditions）**：若新論文與既有論文結論衝突（例如補償是否引發反效果、AI 是否優於真人），**絕對不可覆寫或刪除舊說法**；必須並列雙方結論，並明確指出情境、樣本、失誤嚴重度或操弄差異（Boundary Conditions）。
3. **區分「論文原意」與「綜合推論」**：Agent 自己歸納出的跨篇洞見或研究缺口，須明確標記為綜合分析或待驗證命題，不可寫成特定論文的主張。
4. **PDF 完整閱讀原則**：不可僅憑檔名、標題或前幾頁摘要推論全文結果；若環境無法直接讀取 PDF 全文，使用只讀文字萃取工具（如 `pdftotext` 或 Python `pymupdf`）讀取內文後再撰寫筆記，必要時檢視關鍵圖表頁。

---

## 7. 核心操作工作流（Operations）

### 7.1 `Ingest`（一次一篇、全自動執行）
當使用者提供新論文（對話上傳、指定路徑或提供下載連結）時，依序自動執行：
1. **確認或取得來源**：確認 PDF 已放入 `raw/papers/`（若是連結則先下載至 `raw/papers/`）。
2. **深度閱讀**：完整讀取 PDF 內容，拆解理論、變數、數學／計量模型、研究設計、統計結果與限制。
3. **建立論文頁**：依規則於 `wiki/papers/` 建立 `<FirstAuthorSurname><Year>-<ShortTitle>.md`。
4. **更新概念與綜述頁**：
   - 更新所有相關既有 `wiki/concepts/` 頁面（補充新論文的實證證據、數學式或矛盾邊界條件）。
   - 若有新核心構念達到「2 篇以上論文出現」門檻，新建對應的 `wiki/concepts/` 頁面。
   - 若該子領域達到「3 篇以上」門檻或產生重大跨篇對比，建立或更新對應的 `wiki/syntheses/` 頁面。
5. **更新索引與日誌**：
   - 更新 `wiki/index.md`（分類目錄、一句話摘要與最新統計）。
   - 於 `wiki/log.md` 尾端附加一筆紀錄，格式：`## [YYYY-MM-DD] ingest | <FirstAuthorSurname><Year>-<ShortTitle>`。
6. **回報使用者**：條列本次新建／更新的檔案連結、新發現的跨篇呼應或矛盾點，以及可補充進教學簡報的新觀點。

### 7.2 `Query`（問答與知識沉澱）
1. 先讀取 `wiki/index.md` 快速定位相關頁面，再深入讀取對應的 `papers/`、`concepts/`、`syntheses/` 頁面（必要時才回頭查核 `raw/papers/` 原文）。
2. 回答須附帶明確的標準 Markdown 相對路徑引用。
3. 若回答產出高價值的跨論文比較、理論整合或研究缺口盤點，將結果整理並存為 `wiki/syntheses/` 頁面，並同步更新 `wiki/index.md` 與 `wiki/log.md`（格式：`## [YYYY-MM-DD] query | <主題簡述>`）。

### 7.3 `Lint`（定期知識庫健康檢查）
每新增 **5 篇論文**，或使用者主動要求健康檢查時執行：
1. 檢查所有 `wiki/` 內的標準 Markdown 相對路徑連結是否有效（無斷連）。
2. 檢查 `wiki/index.md` 是否與 `papers/`、`concepts/`、`syntheses/` 實際檔案一致。
3. 檢查是否有同義但分開命名的概念頁需要合併、是否有達門檻卻尚未建頁的重要概念、以及是否有孤島頁面缺乏雙向連結。
4. 檢查跨論文矛盾點是否已清楚標註邊界條件，並建議值得補充的新文獻方向。
5. 將檢查與修復結果寫入 `wiki/log.md`（格式：`## [YYYY-MM-DD] lint | <檢查範圍與摘要>`）。

### 7.4 `Build / Sync Slides`（Graph 狀態機流程與教學型 HTML 簡報規範）
當使用者要求製作或更新教學型 HTML 簡報時，Agent 必須依下列 **Graph 狀態機（雙關卡＋局部可重跑）** 依序推進，並嚴守設計系統與內容溯源規範：

#### A. 簡報生成 Graph 工作流（State Machine）
- **共享狀態（State）**：`brief`（主題／受眾／頁數與時長）、`evidence_bundle`（Wiki 出處彙整）、`outline`（大綱）、`slide_specs`（逐頁文案與視覺配置，保留於對話與 `DECK_DATA`，不額外產生 specs 散落檔）、`target_slides`（局部更新之頁碼集合）、`check_logs`。
- **節點與檢查路徑**：
  1. **`Collect_Context` → `Check 1（Wiki 缺口檢查）`**：
     - 讀取 `wiki/index.md` 定位相關 `syntheses/`、`concepts/`、`papers/`，並盤點 `assets/` 可用素材（不改動 `assets/`）。
     - **Check 1**：確認目標主題在 `wiki/` 是否有足夠論文／理論支撐；若不足，**立即暫停並回報缺口**，禁止憑空編造內容。
  2. **`Draft_Outline` → `Check 2（大綱自動檢查）` → `Human Gate 1（大綱確認）`**：
     - 依「研究生教學敘事邏輯」於對話中產出大綱（頁碼、標題、教學目的、核心論點、預定版型與 Wiki 出處）。
     - **Check 2**：確認每頁論點皆有出處、涵蓋跨篇矛盾與邊界條件、頁數節奏符合需求；不通過則退回 `Draft_Outline` 修正。
     - **Human Gate 1**：呈現大綱並**暫停等待使用者確認**；若使用者要求調整結構或頁數，退回 `Draft_Outline`，定案後才進入下一階段。
  3. **`Draft_Slide_Specs` → `Check 3（逐頁內容與設計預檢）`**：
     - 依定案大綱展開逐頁完整文案、精確統計數據、LaTeX 公式、講者教學筆記、版型模板、SVG 結構與九色配對（不另存 specs 檔案）。
     - **Check 3**：核對數據／公式零幻覺、字數符合 `1600 × 900` 容量預算、正文對比 ≥ 4.5:1（大字 ≥ 3:1）、不連續撞版型、無無語意 emoji；不通過則退回重寫該頁。
  4. **`Build_HTML` → `Check 4a（靜態規範檢查）` / `Check 4b（按需實機預覽）` → `Human Gate 2（最終 HTML 驗收）`**：
     - 將定案內容集中寫入單檔 HTML 的 `DECK_DATA` JS 物件，輸出至 `slides/<deck-name>.html`。
     - **Check 4a（每次必跑）**：掃描確認 `:root` 外無散落 HEX、無漸層／陰影／毛玻璃、無外部 URL／CDN／`fetch`、JS 語法與頁數完整；失敗則退回 `Build_HTML` 修復。
     - **Check 4b（按需執行）**：僅於使用者主動要求瀏覽器預覽時，開啟實機渲染檢視溢位與重疊。
     - **Human Gate 2**：交付使用者驗收。
  5. **局部重跑路由（Partial Rerun）**：
     - 當 `Human Gate 2` 需微調特定頁面，或未來 Wiki 新增論文僅影響部分章節時，直接鎖定 `target_slides` 局部重跑：`Node 3 → Check 3 → Node 4 → Check 4a`（改文案／數據退回 `Node 3`；僅改版型／色票退回 `Node 4`），保留其他已定案頁面不動。
  6. **`Sync_Wiki`**：
     - 驗收通過後，於 `wiki/log.md` 記錄版本（格式：`## [YYYY-MM-DD] slides | <簡報名稱>`）；若大綱具跨篇整合價值且經確認，可沉澱至 `wiki/syntheses/`。

#### B. 編輯式幾何設計系統（Swiss Editorial & Poster Style）
1. **內容來源與結構**：
   - 以 `wiki/syntheses/`、`wiki/concepts/` 與 `wiki/papers/` 為唯一內容來源，針對**研究生**設計兼具理論推導、實證對照、情境案例與研究缺口的簡報架構。
   - 需保留的數學公式與推導，於 HTML 中以離線可用方式正確呈現；架構流程以 inline SVG 或語意化 DOM 呈現，**不可將文字或圖解扁平化為整頁圖片**。
2. **技術與離線可編輯規格**：
   - **畫布與輸出**：`16:9` 比例、設計座標 `1600 × 900` px（依視窗等比例縮放），單檔自包含（`HTML5 + 內嵌 CSS + 原生 JavaScript + inline SVG`）輸出至 `slides/<deck-name>.html`，離線可用（不依賴 CDN、外部 API 或 `fetch`）。
   - **資料集中管理**：投影片文字、指標數據與講者備忘集中於單一 JavaScript 物件（如 `DECK_DATA`），方便直接修改原始碼或後續由 Wiki 同步更新。
   - **支援次要功能**：提供鍵盤換頁（`←`/`→`/`Space`）、講者教學筆記抽屜（`N`）、全頁縮圖總覽（`G`）與瀏覽器列印／另存 PDF 模式。
   - **字型**：中文優先 `"Noto Sans CJK TC"`（fallback：`"Noto Sans TC", "Microsoft JhengHei", "PingFang TC"`），英文／數字優先 `"Arial"`，短引言可選 `"Noto Serif CJK TC"`；量測或排版前等待 `document.fonts.ready`。
3. **九色編輯色票與視覺紀律（`:root` 單一來源）**：
   - 所有色彩、字級、間距與圓角集中定義於 CSS `:root`，**禁止散落任意色碼**，亦不可使用純黑（`#000`）或純白（`#FFF`）。
   - 限定使用九色色庫：
     - `muted_black`: `#1D1D1B`（預設文字／反轉深底）
     - `seashell`: `#EAE4DA`（預設米白底／反轉淺字）
     - `lavender`: `#808BC5`、`tea`: `#245E55`、`pink_quartz`: `#EAA7C7`、`tangerine`: `#ED773C`、`mustard_yellow`: `#EAC119`、`sky`: `#9ED6DF`、`red_passion`: `#C63F3E`
   - 嚴守對比度（正文 ≥ 4.5:1、大字 ≥ 3:1，例如 `tangerine` / `lavender` / `mustard_yellow` / `sky` / `pink_quartz` 搭 `muted_black` 深字；`tea` 搭 `seashell` 淺字；`red_passion` 僅作大字標題、強調線條或局部標籤）。
   - **禁止元素**：漸層、毛玻璃、陰影（`box-shadow`）、立體材質、發光、裝飾性噪點、無語意 emoji／卡通圖示，以及每頁重複的等大三欄條列牆。
   - **善用視覺語彙**：平塗色塊、細線弧形與圓形節點、大括號分組、大型引號／幾何標點、雜誌式不對稱版面、以及深色底＋大圓角實色塊＋巨型指標的數據圖表頁。
4. **素材引用與日誌同步**：
   - 若需要使用簡報圖片或視覺貼圖，從 `assets/` 讀取引用（不可改動 `assets/` 內任何檔案），優先以相對路徑或適當方式嵌入。
   - 產出或同步後，於 `wiki/log.md` 記錄版本（格式：`## [YYYY-MM-DD] slides | <簡報名稱>`）。
