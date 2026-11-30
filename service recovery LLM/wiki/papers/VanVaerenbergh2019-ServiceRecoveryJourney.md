---
title: "The Service Recovery Journey: Conceptualization, Integration, and Directions for Future Research"
type: paper
cite_key: "VanVaerenbergh2019"
authors: ["Yves Van Vaerenbergh", "Dorottya Varga", "Arne De Keyser", "Chiara Orsingher"]
year: 2019
venue: "Journal of Service Research, 22(2), 103-119"
subtopics: ["service-recovery-journey", "organizational-responses", "customer-experience", "research-agenda"]
theories: ["Customer Journey / Customer Experience", "Social Exchange Theory", "Justice Theory", "Resource Exchange Theory", "Social Resource Theory", "Goal Theory / Goal Systems Theory"]
methods: ["Conceptualization", "Systematic Literature Synthesis (230 articles)"]
raw_pdf: "../../raw/papers/VanVaerenbergh2019-ServiceRecoveryJourney.pdf"
updated: 2026-11-29
---

# VanVaerenbergh2019: 服務補救旅程概念化與組織回應統合 (The Service Recovery Journey: Conceptualization, Integration, and Directions for Future Research)

## 一句話白話核心 (Plain-Language Takeaway)
> 服務補救不是「客人抱怨、公司道歉賠錢」的單點事件，而是一段由**補救前（Prerecovery）、補救中（Recovery）、補救後（Postrecovery）**組成的動態「服務補救旅程（Service Recovery Journey, SRJ）」；過去 96.9% 的研究只擠在「補救中」，忽略了補救前後與顧客常態旅程的互動，才導致實務上補救滿意度依然低落。

---

## 基本資料與研究脈絡
- **引用資訊**：Van Vaerenbergh, Y., Varga, D., De Keyser, A., & Orsingher, C. (2019). The Service Recovery Journey: Conceptualization, Integration, and Directions for Future Research. *Journal of Service Research*, 22(2), 103–119. DOI: `10.1177/1094670518819852`
- **研究痛點與背景**：
  - 服務失誤（Service Failure）頻繁發生，但顧客滿意度極低：根據 *2017 National Customer Rage Survey*（CCMC 2017），56% 的美國家庭在過去 12 個月內經歷過至少一次產品或服務問題，卻僅約 **20%** 對企業回應完全滿意，且平均每次補救需經歷 **4.1 次接觸（contacts per recovery）**。
  - 既有研究過度採用**靜態、交易導向、單一時間點（single-point-in-time）**的觀點（discrete organizational actions），忽略時間動態性與多接觸點累積的體驗。
- **核心研究目的（三大貢獻）**：
  1. 提出並概念化 **Service Recovery Journey (SRJ)** 三階段模型，釐清 SRJ 與顧客常態旅程（Regular Customer Journey）的互動關係。
  2. 統合 **230 篇期刊論文**中的 **21 項組織回應選項**，結合 SRJ 三階段與 Gelbrich and Roschk (2011) 的回應三分法建立二維架構。
  3. 盤點研究缺口，提出未來研究議程（Table 2）及提升研究實務影響力的 **6 項準則**。

---

## 理論架構、模型與數學推導

### 核心理論基礎
1. **顧客體驗與顧客旅程觀點 (Customer Experience & Customer Journey)**：
   - 沿用 Lemon and Verhoef (2016) 將常態顧客旅程分為 `prepurchase`、`purchase`、`postpurchase` 三階段；指出服務失誤可在任一階段打斷常態旅程，觸發獨立但與之互動的 **SRJ**（概念化基礎可追溯至 Miller, Craighead, & Karwan 2000）。
2. **回應分類三分法 (Gelbrich & Roschk 2011)**：
   - 將組織回應分為三大類：**補償 (Compensation)**、**員工正向行為 (Favorable Employee Behavior)**、**組織程序 (Organizational Procedures)**。
3. **從交換理論擴展至目標理論 (From Exchange Theories to Goal Theory)**：
   - 既有研究大多立基於 **Social Exchange Theory**（Equity Theory / Justice Theory）、**Resource Exchange Theory**（Roschk & Gelbrich 2014）與 **Social Resource Theory**（Roschk & Gelbrich 2017），主張以「對等資源」彌補損失（例如金錢損失補金錢、社會損失補道歉）。
   - 本文主張導入 **Goal Theory / Goal Systems Theory**（Diener & Fujita 1995; Kruglanski et al. 2002）作為互補：服務失誤真正引發負面情緒的往往是**目標受阻（Goal Blockage）**（例如航班取消導致無法與家人度假或趕不上婚禮），而顧客具有高度的**目標異質性（Goal Heterogeneity）**，單靠交換式補救（例如重訂下一班機）未必能幫助顧客達成原本或衍生出的核心目標。

### 概念架構與 SRJ 三階段機制圖

```mermaid
flowchart LR
    RJ["Regular Customer Journey<br/>(Prepurchase / Purchase / Postpurchase)"] -->|Service Failure 發生| Pre["1. Prerecovery Phase<br/>察覺失誤 → 情緒/認知評估 → 首次接觸前<br/>(組織程序: Facilitation, Initiation)"]
    Pre --> Rec["2. Recovery Phase<br/>首次接觸 → 解決或放棄<br/>(Compensation + Employee Behavior + Procedures)"]
    Rec -->|滿意解決| PostOK["3a. Postrecovery (正向)<br/>恢復常態旅程 / 可能出現 SRP"]
    Rec -->|不滿意或無解| PostBad["3b. Postrecovery (Double Deviation)<br/>憤怒、報復或重啟新的 SRJ"]
    PostOK -->|組織流程延續| PostProc["Postrecovery 組織程序:<br/>Follow-up / Process Recovery Communication"]
    PostBad -->|組織補救| PostProc
```

### SRJ 與常態顧客旅程（Regular Journey）的三種互動路徑
1. **暫時中斷（Temporary halt）**：顧客暫停常態旅程等待修復（如網路斷線等待恢復）。
2. **放棄旅程（Abandonment）**：顧客直接中止原旅程（如飯店冷氣故障而提前退房）。
3. **平行運作且延續（Parallel and continuing）**：補救流程與常態旅程同步進行，甚至在常態旅程結束後仍持續（如邊參加研討會邊與航空公司處理遺失行李）。

### 關鍵數學式／模型／演算法
- 本篇屬於**概念建構與文獻統合（Conceptual & Review Article）**，全文未提出計量迴歸方程式、結構方程式（SEM）數學表達、Loss Function 或演算法虛擬碼；其核心形式化產出為「**SRJ 3 階段 × 3 類組織回應**」二維整合架構（Figure 1）與 21 項回應之出現比例統計（Table 1）。

---

## 研究方法與實驗設計
- **研究方法**：系統性文獻回顧與編碼統合分析（Systematic Synthesis），共分析 **230 篇期刊論文**（收錄細節列於該文 Online Appendix A / B）。
- **文獻分布特徵（揭示既有研究高度集中與偏斜）**：
  - **SRJ 階段覆蓋率**：Prerecovery 僅 **4.8%**、Recovery 高達 **96.9%**、Postrecovery 僅 **7%**。
  - **失誤發生的常態旅程階段**：Prepurchase 僅 **1%**、Purchase **54%**、Postpurchase **20%**、無法辨識 **25%**。
  - **產業情境分布**：餐廳（Restaurants）**23.5%**、飯店（Hotels）**19.6%**、實體與線上零售（Off-line and online retail）**18.3%**、航空（Airlines）**10.4%**（高度集中於簡單雙邊 dyadic 互動情境）。
  - **既有研究方法分布**：情境實驗法（Scenario-based experiments）**55.7%**、回溯性問卷（Retrospective surveys）**38.7%**（其餘約 5.6% 為其他方法）。

---

## 核心發現與架構整合結果

### 1. 21 項組織回應選項在 SRJ 的分布與定義（Table 1 & Figure 1）

| SRJ 階段 | 回應類別 | 組織回應選項（括號為 230 篇文獻出現比例 %） | 代表文獻 |
| :--- | :--- | :--- | :--- |
| **Prerecovery** (4.8% 論文涵蓋) | Organizational procedures | **Facilitation**（抱怨管道便利性，14.3%）、**Initiation**（顧客抱怨前主動啟動補救，2.6%） | Davidow (2003); Xu et al. (2014) |
| **Recovery** (96.9% 論文涵蓋) | Compensation | **Apology**（道歉，53.3%）、**Immediate monetary compensation**（即時金錢補償，43.9%）、**Delayed monetary compensation**（延遲金錢補償/折價券，40.0%）、**New/reperformed service**（重作服務，24.3%）、**New/replacement goods**（更換商品，13.0%） | Liao (2007); Roschk & Gelbrich (2014) |
| **Recovery** | Favorable employee behavior | **Justification**（訴諸上位目標之正當化解釋，25.7%）、**Courtesy**（禮貌尊重，16.1%）、**Empathy**（同理心，12.2%）、**Effort**（努力投入，11.3%）、**Excuse**（推託外部原因，10.0%）、**Willingness to listen**（傾聽意願，8.7%）、**Credibility feedback**（改善承諾/懲處員工以防再犯，7.8%）、**Referential account**（向下比較安慰，3.5%） | Bradley & Sparks (2012); Liao (2007); Tax et al. (1998); Mostafa et al. (2014); Wang et al. (2009); Nguyen & McColl-Kennedy (2003); Johnston & Fern (1999); Bonifield & Cole (2008) |
| **Recovery** | Organizational procedures | **Recovery time**（補救反應與解決時間，20.4%）、**Customer participation**（顧客共同參與設計補救，10.0%）、**Employee empowerment**（前線員工授權，4.8%）、**Flexibility**（個案彈性處理，3.0%） | Hogreve et al. (2017); Roggeveen et al. (2012); Hocutt & Stone (1998); Sparks & McColl-Kennedy (2001) |
| **Postrecovery** (7% 論文涵蓋) | Organizational procedures | **Follow-up**（事後滿意度追蹤，3.9%）、**Process recovery communication**（向顧客溝通已採取的流程預防改善，2.6%） | Mostafa et al. (2014); Van Vaerenbergh et al. (2012) |

*(註：Table 1 顯示單一選項在全體 230 篇的編碼出現比例，如 Facilitation 為 14.3%；而內文 p. 105 依該研究階段編碼歸納，僅 4.8% 的論文真正檢視 Prerecovery 階段的組織行動。)*

### 2. 跨階段遞延效果與回應組合交互作用（文獻整合重要實證規律）
- **補救後階段的 Carryover Effect（條件相反！）**：
  - **Follow-up（事後追蹤）**：**只有**在 Recovery 階段問題已有效解決時才對顧客結果有正向效果（Mostafa, Lages, & Sääksjärvi 2014）。
  - **Process recovery communication（流程改善溝通）**：在 Recovery 階段**未獲滿意解決**的顧客，對流程改善溝通的反應反而比已滿意者更正向（Van Vaerenbergh, Larivière, & Vermeir 2012）；重大失誤時甚至影響異常股價報酬（Rasoulian et al. 2017）。
- **時間容忍區間（Recovery Time Zone of Tolerance）**：顧客對補償的期望隨補救時間呈現**倒 U 型（inverted U-shape）**——經過一段無差異期後，補償期望先上升、長期則下降（Hogreve, Bilstein, & Mandl 2017）；且**自動回覆（automatic e-mail replies）跟完全不回覆一樣無效**（Mattila et al. 2013）。
- **回應組合的交互與反效果**：
  - 態度粗魯且沒道歉就給金錢補償，會讓顧客覺得被「收買（bought off）」（Wirtz & Mattila 2004）。
  - 道歉搭配正向員工行為與及時重作服務，可降低顧客要求額外金錢補償的傾向（Hogreve et al. 2017）；讓顧客在補救中被傾聽（heard），同樣降低補償需求（Roggeveen, Grewal, & Tsiros 2012）。
  - 若由顧客自己被迫發起參與補救（customer-initiated participation），顧客參與的效果微弱（Xu et al. 2014）。
  - 彈性（Flexibility）若缺乏清楚解釋，可能引發其他顧客的負向不公平感（Sparks & McColl-Kennedy 2001）。

---

## 邊界條件與研究限制 (Boundary Conditions & Limitations)
1. **「沒有單一標準 SRJ」**：SRJ 的長度與複雜度取決於失誤類型（如高關鍵性的核心服務失誤 vs. 低嚴重度的過程失誤）、顧客特徵與組織情境，不可一體適用。
2. **Service Recovery Paradox (SRP) 的實務限制**：作者明確警告（Note 3）**不應把 SRP 當作主動行銷策略**，因為 SRP 只影響有向企業抱怨的少數顧客，且既有研究顯示即使看似補救成功，顧客信任仍未必完全恢復（Basso & Pizzutti 2016）。
3. **研究範疇界定**：本文聚焦「涉及焦點組織參與」的 SRJ；實際上顧客也可能只透過反芻思考（rumination）或向親友抱怨完成自我調適而不接觸企業（Note 1），另事前緩衝措施（如品牌權益、CSR、事先預警 inoculation）被排除在 SRJ 本體之外（Note 4）。
4. **方法論與情境代表性限制（作者批判既有領域）**：既有研究過度依賴情境實驗（55.7%）與回溯問卷（38.7%）、衡量多為感知指標而非真實留存/財務指標（CLV, churn, stock returns），且過度集中於餐旅、零售、航空的雙邊互動。

---

## 研究生教學重點與研究缺口 (Teaching Notes & Research Gaps)

### 教學切入點與情境故事（可直接用於 HTML 簡報）
- **迷思破除：「企業把補救當成本，而非投資」**：用 *2017 National Customer Rage Survey*（56% 遇問題、僅 20% 完全滿意、平均聯絡 4.1 次）破題，對比 Morgeson et al. (2018) 的 10 年縱貫發現——投訴處理對顧客忠誠度的重要性近年顯著上升。
- **一張圖講懂時間維度盲點（Figure 1 空白格教學法）**：秀出「Prerecovery (4.8%) / Recovery (96.9%) / Postrecovery (7%)」的懸殊研究比例，讓研究生一眼看出為甚麼學界與業界只盯著「補救當下」，卻忽略「事前不方便抱怨」與「事後不追蹤／不溝通改善」。
- **生活化情境對比「交換理論 vs. 目標理論」**：用「航班取消」案例教學——目標是「帶家人度假」vs.「趕去參加婚禮」，交換理論只教你幫他重訂下一班機；目標理論卻提醒企業應該協助達成核心目標（如延住一天、提供貴賓室梳洗、代訂計程車）。
- **補救後期的「二選一策略」對照**：滿意者給 **Follow-up**，未完全滿意者給 **Process recovery communication**（若搞反效果會大打折扣）。

### 可延伸的研究缺口 (Research Gaps, 整理自 Table 2 與第 108–114 頁)
1. **Prerecovery 空白地帶**：企業利用 AI/ML 主動偵測失誤（如信用卡盜刷攔截）並主動告知（Initiation），究竟會提升透明度信任還是引發不安全感？抱怨管道為何仍有高達近 6:1 偏好電話勝過網路？是否對「報錯／抱怨」給予誘因（如點數、遊戲化徽章）會誘發投機行為？
2. **Recovery 中的科技與人機交接**：如何設計自助服務／AI（如 Chatbot）與真人客服之間的無縫轉接（Seamless transitions）？如何在科技中介補救中營造互動公平（Interactional justice）？
3. **Postrecovery 與 Double Deviation**：如何從「雙重偏離」修復信任？顧客最多能承受幾次 SRJ 重啟（restarts）？由第一線處理員工還是客服主管進行後續追蹤效果更好？
4. **多方服務網絡與多通路整合**：在共享經濟或醫療等 Multiactor 網絡中，顧客常歸因錯誤或怪罪所有參與者；企業跨部門資料孤島（例如還在補救中卻收到促銷廣告）如何透過即時 AI 消除？
5. **方法論與真實行為/財務指標缺口**：採用行動日記（mobile diaries）、文字探勘、聯合分析（conjoint）、神經科學工具，以及 Return on Recovery Investment 的財務建模。

---

## 相關連結與候選概念標記
- **原文檔案**：`../../raw/papers/VanVaerenbergh2019-ServiceRecoveryJourney.pdf`（待確認放入 `raw/papers/`）
- **已建立概念頁與綜述頁**：
  - [公平理論 (Justice Theory)](../concepts/justice-theory.md)
  - [員工授權與彈性 (Employee Empowerment & Flexibility)](../concepts/employee-empowerment.md)
  - [流程補救與組織學習 (Process Recovery & Organizational Learning)](../concepts/process-recovery-and-learning.md)
  - [組織視角與多方服務補救綜述](../syntheses/organizational-and-multiactor-recovery.md)
- **候選概念（尚未達 2 篇以上實質對照門檻，待後續論文納入後升格為 `../concepts/` 獨立頁面）**：
  - `service-recovery-journey` (SRJ 三階段架構)
  - `service-recovery-paradox` (SRP 服務補救悖論)
  - `double-deviation` (雙重偏離)
  - `goal-theory` (目標理論 / 目標異質性)
  - `process-recovery-communication` (流程補救溝通)
- **相關論文**：[Yu2025: 中國領先航空服務失誤與跨組織補救流程再思考](Yu2025-AirlineServiceRecovery.md)（直接回應本篇對服務提供者視角、多方利害關係人與檔案實證研究的呼籲）
- **返回索引**：[知識庫索引 (Index)](../index.md)
