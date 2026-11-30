---
title: "Rethinking service failure and recovery process: insights from a leading airline in China"
type: paper
cite_key: "Yu2025"
authors: ["Zhicheng Yu", "Jingyan Zhou", "Pingping Jiang", "Shang Liu"]
year: 2025
venue: "International Journal of Contemporary Hospitality Management, 37(8), 2676-2693"
subtopics: ["airline-service-recovery", "service-provider-perspective", "informational-justice", "multi-stakeholder-recovery", "information-asymmetry"]
theories: ["Justice Theory (Four-Dimensional)", "Attribution / Responsibility Judgment", "Two-Sided Information Asymmetry"]
methods: ["Mixed-Methods", "Archival Data Analysis (432 records)", "Semi-Structured Interviews (11 interviews)", "Thematic Analysis (Braun & Clarke 2006)", "Sankey Diagram Visualization"]
raw_pdf: "../../raw/papers/Yu2025-AirlineServiceRecovery.pdf"
updated: 2026-11-29
---

# Yu2025: 中國領先航空服務失誤與跨組織補救流程再思考 (Rethinking service failure and recovery process: insights from a leading airline in China)

## 一句話白話核心 (Plain-Language Takeaway)
> 過去研究幾乎只從「顧客問卷」出發，忽略航空公司的真實難處。這篇研究用中國領先航空 **432 筆真實客訴檔案**與 **11 位航空／OTA／機場人員深度訪談**證明：**「資訊不對稱」才是航空業最被低估的失誤主因**（而且常因資訊超載與系統同步延遲，連企業自己也是受害者）；在補救時，航空業採取**「法規優先、彈性其次」**並嚴控昂貴的現金賠償，最依賴、最有效的反而是低成本的**「資訊公平 (Informational Justice)」**（清楚解釋政策與改簽指引），為四維公平理論提供了強力的實務證據。

---

## 基本資料與研究脈絡
- **引用資訊**：Yu, Z., Zhou, J., Jiang, P., & Liu, S. (2025). Rethinking service failure and recovery process: insights from a leading airline in China. *International Journal of Contemporary Hospitality Management*, 37(8), 2676–2693. DOI: `10.1108/IJCHM-09-2024-1410`
- **研究缺口與脈絡（直接回應 [VanVaerenbergh2019](../papers/VanVaerenbergh2019-ServiceRecoveryJourney.md) 與 Grégoire & Mattila 2021）**：
  1. **理論維度爭議**：[公平理論 (Justice Theory)](../concepts/justice-theory.md) 在服務補救領域究竟是傳統「三維」（分配、程序、互動），還是應依 Greenberg (1993) 與 Colquitt (2001) 拆出獨立的第四維「資訊公平 (Informational Justice)」？既有研究對「解釋 (Explanation)」的效果結論分歧。
  2. **方法與視角單一**：文獻過度仰賴顧客視角的情境實驗與問卷，缺乏從**服務提供者 (Service Provider)** 視角出發的真實檔案與質性研究。
  3. **多方利害關係人缺口**：航空服務高度依賴航空公司、線上旅遊平台（OTAs）與機場現場協作，既有研究少有探討跨組織補救流程與衝突。

---

## 理論架構、模型與數學推導

### 核心理論基礎
- **四維公平理論 ([Justice Theory](../concepts/justice-theory.md))**：
  - **Distributive Justice（分配公平）**：金錢補償、非金錢補償（哩程、升等）。
  - **Procedural Justice（程序公平）**：快速回應（Quick response）、彈性處理（Flexible handling）、事後追蹤（Follow-up）。
  - **Interpersonal Justice（人際公平）**：展現同理心、禮貌與情緒安撫（Showing empathy）。
  - **Informational Justice（資訊公平 — 本研究主張獨立拆出）**：提供政策解釋與具體解決建議（Providing explanation and suggestion）。
- **法規與授權張力 ([員工授權與彈性 (Employee Empowerment)](../concepts/employee-empowerment.md))**：與強調前線高度授權的餐旅業不同，航空業高度受法規與標準作業程序規範，呈現「**法規優先、彈性其次 (regulation first, flexibility second)**」原則。
- **非故意雙邊資訊不對稱 (Unintentional / Two-Sided Information Asymmetry)**：借鏡供應鏈失誤理論（Kauppi et al. 2024），指出資訊不對稱不一定源於企業惡意剝削，而可能是顧客端的「資訊超載 (Information overload)」與 OTA 端的「系統更新延遲」。

### 航空業多方服務補救流程模型（整理自 Figure 3, p. 2687）

```mermaid
flowchart TD
    C["收到客訴 Complaints Received<br/>初步評估失誤原因與顧客歸因/訴求"] --> Attr{"航空公司內部獨立歸因判斷<br/>Determine Attribution"}
    Attr -- "歸屬 Airline" --> Pol{"訴求是否挑戰<br/>既有政策法規?"}
    Pol -- "否 No (合規)" --> Std["依政策標準處理<br/>(例如提供補償) → Settled"]
    Pol -- "是 Yes (超規)" --> Exp["依公開政策提供<br/>詳細解釋 (Informational Justice)"]
    Exp --> App{"顧客是否接受?"}
    App -- "接受" --> Set1["Settled"]
    App -- "不接受" --> HQ["上報總部客服部門申請彈性處理<br/>Escalate to HQ Customer Care → Settled"]

    Attr -- "歸屬 OTA" --> OtaR{"核實 OTA 是否<br/>對失誤負責?"}
    OtaR -- "是 Yes" --> OtaC["OTA 依政策補償 → Settled<br/>(若為介面未更新: 學習政策並更新系統<br/>由 Airline 監督審查)"]
    OtaR -- "否 No" --> OtaE["OTA 蒐證並呈報 Airline<br/>向顧客進一步解釋 → Settled"]

    Std -. "現場協作 (行李/航班異動)" .-> Airport["機場 Airport<br/>現場急難支援"]
```

### 關鍵數學式／模型／演算法
- 本研究採**混合研究方法（檔案主題分析＋深度訪談＋桑基圖視覺化）**，未建立迴歸方程式、結構方程式（SEM）或演算法模型。

---

## 研究方法與實驗設計
- **研究設計**：混合方法（Mixed-Methods），結合真實營運檔案資料與多方利害關係人深度訪談。
- **資料來源 1 — 航空公司客服檔案（Archival Data）**：
  - 來源：中國領先航空公司某分公司線上客服中心（第二作者任職於中國南方航空四川分公司，經企業授權取得）。
  - 時間範圍：**2021 年 10 月 – 2022 年 9 月**。
  - 樣本篩選：原始 **480 筆**線上客訴處理紀錄，排除 **48 筆**「未解決或需長期爭議處理」的案件後，保留 **432 筆有效已結案紀錄**進行分析；其中 **396 筆（91.7%）**係透過代理商／OTA 訂票。
- **資料來源 2 — 半結構式深度訪談（In-Depth Interviews）**：
  - 時間：**2024 年 12 月 – 2025 年 1 月**，以線上會議軟體進行，共 **11 位**受訪者，每次 **90–120 分鐘**。
  - 受訪對象涵蓋三方：航空公司線上與線下客訴人員、機場現場處理人員（如機場值班經理）、與航空協作的 OTA 客服與行銷人員。
- **分析方法與信度**：
  - 依 **Braun & Clarke (2006)** 六階段主題分析法，使用 **NVivo 20** 進行編碼。
  - 兩位作者獨立進行第二輪編碼以驗證信度，**編碼員間一致性（Intercoder reliability）達 87%**。
  - 利用 **Sankey Diagram（桑基圖，Figure 2）** 視覺化「5 大失誤主題 ↔ 7 大補救策略」之流量強弱與子主題層級。

---

## 核心發現與假設檢定結果

### 1. 五大服務失誤主題（按主題分析與 Sankey 流量特徵）
1. **Refund complaints（退票／退款申訴）**：**出現頻率最高**（含退款處理進度、退票手續費爭議、政策爭議、流程複雜、特殊退票請求），造成直接經濟損失。
2. **Information asymmetry（資訊不對稱）**：**最關鍵的新發現**（含航班異動通知不足、航班細節不透明、航空通知延遲或遺漏、政策條款複雜）。主因並非企業刻意欺瞞，而是訂票時大量條款導致顧客**資訊超載**漏看通知，加上 **OTA IT 系統來不及同步航空最新退改政策**。
3. **Flight problems（航班問題）**：航班取消、延誤、機型變更。屬於嚴重度高的**結果失誤 (Outcome failures)**，與飯店/餐旅業 80% 發生於入住期間且偏重服務人員互動失誤形成強烈對比。
4. **Reservation and ticketing（訂位與票務問題）**：票價劇烈波動引發不公平感、訂票系統錯誤。
5. **Customer service complaints（客服申訴）**：員工態度不佳或處理效率低落——**在本次實證中反而不如過往文獻所稱那樣顯著**（挑戰 Herjanto et al. 2022 認為員工態度是主要不滿來源的結論）。

### 2. 七大補救策略與四維公平理論對應（Sankey 圖流量規律）
- **Informational Justice（資訊公平）**：**Providing explanation and suggestion（提供政策解釋與處理建議）** 為**全研究使用率最高**的策略，廣泛應用於所有失誤類型（包含退票、航班問題與資訊不對稱），是不需額外財務成本的高效替代方案。
- **Distributive Justice（分配公平）**：包含 **Monetary compensation（金錢補償）** 與 **Nonmonetary compensation（非金錢補償，如哩程、升等）**。
  - **打破「慷慨賠償」迷思**：Sankey 圖顯示強流量主要集中於「退票申訴 → 金錢補償」，但**即便在退票申訴中，也只有不到一半獲得金錢補償**（挑戰 Migacz et al. 2018 主張「超越期待的補償」最有效之觀點）；非金錢補償則極少使用。
- **Procedural Justice（程序公平）**：**Quick response（快速回應）**、**Flexible handling（彈性處理）**、**Follow-up（事後追蹤）**。其中 Quick response 與 Follow-up 平均應用於各類失誤，但 Flexible handling 因法規限制極為少見。
- **Interpersonal Justice（人際公平）**：**Showing empathy（展現同理心）**。在線上客訴檔案中極少出現；在機場線下訪談中雖被視為安撫情緒的基礎，但**單靠同理心不足以解決問題，仍需搭配清晰準確的資訊說明（Informational Justice）**，實證支持將資訊公平與人際公平拆分為獨立構念。

### 3. 跨組織協作與張力（Airline × OTA × Airport）
- **獨立歸因與責任承擔**：航空公司不直接採信顧客的責任歸因，而是內部查核歸屬 Airline 或 OTA；但即便問題出自 OTA，航空仍負最終補救監督責任。
- **「法規優先、彈性其次」原則**：面對超規訴求，一線人員幾乎無授權直接破例（須上報總部客服），多數顧客在清楚理解政策依據後便能接受。
- **航空與 OTA 的雙重張力**：多方轉介拖慢補救速度；航空頻繁更新退改簽政策，讓 OTA 技術團隊因更新不及而面臨顧客投訴與航空罰款（例如訪談 I-06）。

---

## 邊界條件與研究限制 (Boundary Conditions & Limitations)
1. **研究視角單一**：完全從服務提供者檔案與員工訪談出發，未與同一批顧客的主觀滿意度／公平感知做配對驗證。
2. **倖存者偏誤（僅納成功案例）**：480 筆檔案中排除了 **48 筆「未解決或需長期爭議」的失敗／僵持案例**，因此無法解釋為什麼某些補救會走向失敗或 Double Deviation。
3. **產業與文化邊界**：樣本限定於中國航空業；高度法規化、標準化且以「結果失誤」為主的航空業，其「少彈性、少人際安撫、重資訊解釋」的結論，不可直接類比到高互動、高授權的餐旅或精品零售業。

---

## 研究生教學重點與研究缺口 (Teaching Notes & Research Gaps)

### 教學切入點與情境故事（可直接放入教學簡報）
- **理論攻防亮點：「公平理論究竟是 3 維還是 4 維？」**：用機場櫃檯航班取消的真實情境（I-02 訪談）教學——地勤態度再客氣、再有同理心（Interpersonal Justice），如果講不清楚為何取消、怎麼改簽（Informational Justice），現場乘客依然不會買單！
- **打破教材神話：「航空業真的都用大錢打發客人嗎？」**：對比教科書常引用的高賠償策略（Migacz et al. 2018），實際 432 筆檔案揭露不到半數退票申訴拿到現金賠償，**解釋與建議（Explanation & Suggestion）才是真實世界使用頻率最高的低成本武器**。
- **「雙邊資訊不對稱」案例**：OTA 訂票頁面條款太長（顧客資訊超載沒看）＋ 航空改政策後 OTA IT 來不及更新 ＝ 雙方都委屈的失誤。

### 可延伸的研究缺口 (Research Gaps)
1. **配對「提供者行為 × 顧客感知」**：將企業內部處理紀錄與顧客事後滿意度、信任與再購行為做雙邊配對（Dyadic matching）。
2. **納入「補救失敗／Double Deviation」樣本**：比較本研究排除的 48 筆未解決爭議案與 432 筆成功案，找出資訊公平與法規解釋何時會失效（與 [VanVaerenbergh2019](../papers/VanVaerenbergh2019-ServiceRecoveryJourney.md) 之 Double Deviation 議程直接對接）。
3. **跨產業與 AI 自動化中介**：比較「AI/Chatbot 在高資訊超載情境下提供動態政策摘要與解釋」是否能同時減少資訊不對稱並提升資訊公平。

---

## 相關連結
- **核心理論概念**：[公平理論 (Justice Theory)](../concepts/justice-theory.md)｜[員工授權與彈性 (Employee Empowerment)](../concepts/employee-empowerment.md)｜[流程補救與組織學習 (Process Recovery & Organizational Learning)](../concepts/process-recovery-and-learning.md)
- **跨論文綜述**：[組織視角與多方服務補救綜述](../syntheses/organizational-and-multiactor-recovery.md)
- **對話呼應論文**：[VanVaerenbergh2019: 服務補救旅程概念化與組織回應統合](VanVaerenbergh2019-ServiceRecoveryJourney.md)
- **返回索引**：[知識庫索引 (Index)](../index.md)
