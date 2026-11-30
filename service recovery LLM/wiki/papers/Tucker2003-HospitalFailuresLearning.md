---
title: "Why Hospitals Don't Learn from Failures: Organizational and Psychological Dynamics that Inhibit System Change"
type: paper
cite_key: "Tucker2003"
authors: ["Anita L. Tucker", "Amy C. Edmondson"]
year: 2003
venue: "California Management Review, 45(2), 55-72"
subtopics: ["organizational-learning", "process-recovery", "first-order-vs-second-order", "employee-empowerment", "psychological-safety", "healthcare-service-failure"]
theories: ["Single-Loop vs. Double-Loop Learning (Argyris & Schön)", "System Dynamics (Fix That Fails / Balancing & Reinforcing Loops)", "Psychological Safety"]
methods: ["Ethnographic Observation (239h 25m, 26 nurses, 9 hospitals)", "Follow-up Interviews (12 nurses, 7 hospitals)"]
raw_pdf: "../../raw/papers/Tucker2003-HospitalFailuresLearning.pdf"
updated: 2026-11-30
---

# Tucker2003: 為何醫院無法從失誤中學習—阻礙系統改變的組織與心理動態 (Why Hospitals Don't Learn from Failures)

## 一句話白話核心 (Plain-Language Takeaway)
> 第一線人員每天都在用「急中生智的權宜補救（**一階問題解決 First-order problem solving**）」把眼前難關補起來，讓服務看似正常運轉；但這種「救火成就感」加上過度強調**個人警覺、單位效率與缺乏主管支援的授權（Empowerment）**，反而掩蓋了 **91% 跨部門系統失誤**的根源，最終累積成過勞離職與組織停滯（只有 **7%** 的回應達到嘗試系統改善的**二階問題解決**）。

---

## 基本資料與研究脈絡
- **引用資訊**：Tucker, A. L., & Edmondson, A. C. (2003). Why Hospitals Don't Learn from Failures: Organizational and Psychological Dynamics that Inhibit System Change. *California Management Review*, 45(2), 55–72.
- **背景與服務管理共通性**：
  - 美國醫學研究院（IOM, 2000）估計每年有 **44,000–98,000 人**死於醫療疏失，且醫院財務壓力沉重。
  - 護理工作具有高知識密度、高變異性、在顧客面前即時執行、時間壓力與跨部門高度相依性——與電腦客服、維修技師、航空機組員、教師與第一線客服高度相似（p. 56）。
- **核心謎題**：為什麼連全國公認護理卓越（Nursing excellence / Magnet）的醫院，也無法從日常營運失誤中學習與改善系統？

---

## 理論架構、模型與數學推導

### 1. 過程失誤二分法：Problems vs. Errors
- **Error（錯誤，佔觀察 14%，28/194）**：執行不必要或錯誤的任務，且只要事前資訊傳遞得當即可避免（如病患未經專科醫師審核即被安排大腸鏡前準備）。當事人在犯錯當下**不自覺**，預防需要**管理階層重新設計工作系統**。
- **Problem（問題，佔觀察 86%，166/194）**：因所需物資、資訊、設備、人力未在對的時間／地點／條件出現，或出現干擾物，導致任務中斷（五大類：缺漏或錯誤資訊、設備缺損、等待人力或設備、缺漏或錯誤耗材、同時多工時間需求）。員工**高度自覺**問題存在，且討論「問題」比討論「錯誤」的人際羞恥感（Stigma）更低。

### 2. 問題解決二分法（對應 Argyris & Schön 單圈 vs. 雙圈學習）
- **一階問題解決 (First-order problem solving)**：只修補眼前阻礙讓任務繼續（Work-arounds），不追究根因（如去別單位拿床單或自費叫計程車送洗衣）。
  - 兩條隱性經驗法則：
    1. *只做完成眼前照護所需之事，不多也不少*（出現率 **93%**）。
    2. *向社會距離親近的人求助，而非最能解決根因的人*（遵循率 **42%**，僅 **7%** 破例找醫師或跨部門主管）。
- **二階問題解決 (Second-order problem solving)**：修補當下之餘，主動通報責任部門或主管、分析根因並推動／驗證系統改善（僅 **7%** 達標）。

### 3. 系統動態因果回饋模型（Figure 1：「虛幻的平衡 Illusory Equilibrium / Fix That Fails」）

```mermaid
flowchart LR
    B["Barriers to Task Completion<br/>(任務阻礙)"] -->|+| FO["First-order Effort<br/>(一階救火努力, 93%)"]
    FO -->|+| EFO["Effectiveness of First-order<br/>(短期補救效果)"]
    EFO -->|-| B

    V["Norms of Individual Vigilance<br/>(個人警覺規範)"] -->|+| FO
    Eff["Efficiency Concerns<br/>(單位效率壓力)"] -->|+| FO
    Emp["Empowerment<br/>(撤除主管支援的授權)"] -->|+| FO

    EFO -->|+| Grat["Gratification<br/>(自給自足成就感)"]
    Grat -->|-| SO["Second-order Effort<br/>(二階系統改善, 7%)"]
    FO -->|"Time delay // +"| Burn["Burnout (過勞)"]
    Burn -->|-| SO

    MS["Management Support<br/>(主管在場支援)"] -->|+| PS["Psychological Safety<br/>(心理安全感)"]
    MS -->|+| SO
    PS -->|+| SO
    SO -->|+| ESO["Effectiveness of Second-order<br/>(二階改善效果)"]
    OR["Organization Responsiveness<br/>(組織跨部門回應力)"] -->|+| ESO
    ESO -->|-| LF["Latent Failures (潛在失誤)"]
    LF -->|+| B
```

### 關鍵數學式／財務估算
- 本篇為質性田野觀察與系統動態因果模型，無計量迴歸式；但提供**一階救火的時間與財務成本估算**（p. 60, 67, Notes 23–24）：
  - 每 8 小時班別平均浪費 **33 分鐘**（約佔工時 **8%**）處理本可消除的系統失誤。
  - 以護理師平均年薪 \$40,000 推估，每位全職護理師年損 **\$3,200**；一家 200 床、佔床率 80%、護病比 6:1、每日三班的醫院，每年僅護理重工時間成本保守估計達 **\$256,000**（尚未計入病患併發症延後出院或 ICU 每日 \$1,500–\$2,000 之住院成本）。

---

## 研究方法與實驗設計
- **田野觀察（Ethnographic Observation）**：
  - 於 **9 家醫院**進行共 **239 小時 25 分鐘**直接觀察，追蹤 **26 位護理師**（Table 1）。
  - 樣本選取策略：第 1 家為推動變革中的社區醫院（觀察 82:35，佔 34%），其餘第 2–9 家皆刻意挑選**全國公認護理卓越醫院**（涵蓋 47–433 床、工會與非工會醫院），確保問題並非來自「管理特別差的醫院」。
- **深度訪談**：觀察後於 7 家醫院訪談 **12 位護理師**。
- **信度檢驗**：由兩位非護理背景評分者針對 10 天隨機觀察樣本獨立分類問題類型，評分者間信度 **Cohen's kappa = 0.88**（Note 12）。

---

## 核心發現與實證數據
1. **跨部門邊界失誤佔壓倒性多數**：共記錄 **194 次失誤**，其中 **166 次（86%）為 Problems**、**28 次（14%）為 Errors**（含 39% 護理師執行錯誤、18% 他人錯誤、43% 錯誤流程引發的無效作業）。Problems 中 **88%** 發生於照護準備階段，**91%** 源於跨部門資訊或物資傳遞中斷（如中央供應室、房務、藥局）。
2. **極端不對稱的補救行為**：**93%** 問題僅以一階救火收場（僅 **7%** 觸及二階改善），甚至導致「從別單位拿床單、反而害別單位缺貨」的下游連鎖問題。
3. **三個看似正向卻反過來抑制學習的人力資源特質**：
   - **個人警覺規範 (Individual Vigilance)**：鼓勵獨立解決而不驚動他人，將問題私有化。
   - **單位效率考量 (Efficiency Concerns)**：人力緊繃無餘裕（Slack），被迫快速貼補，做著高負荷卻無附加價值的重工。
   - **去主管化的授權 ([Empowerment](../concepts/employee-empowerment.md))**：把「授權」變成撤除主管與非直接人力支援；**70%** 受訪護理師認為主管期待他們自己搞定小問題，但護理師缺乏跨部門地位與權力去修復供應鏈根源。
4. **三個推動系統學習的槓桿（Levers for Change）**：
   - **Management Support**：主管親臨現場輪班、分擔時間壓力、以身作則示範二階問題解決。
   - **Psychological Safety（心理安全感）**：主管主動邀請表達疑慮並示範承認自身錯誤，消除「求助＝無能」恐懼（Edmondson 1999）。
   - **Organizational Responsiveness**：跨部門真正落實建議，避免員工陷入「說了也沒用」的無力棄權（Futile resignation）。
5. **重新定義「理想員工」（Table 2）**：從安靜補救、默默幫人擦屁股、假裝不犯錯、順從現狀的傳統員工，轉向 **Noisy Complainer**（大聲通報的抱怨者）、**Nosy Troublemaker**（以學習為目的指正同儕）、**Self-Aware Error-Maker**（公開認錯）、**Disruptive Questioner**（不斷質疑現狀）。

---

## 邊界條件與研究限制 (Boundary Conditions & Limitations)
1. **情境放大效應**：研究樣本刻意挑選高壓、高風險的醫院護理單位（且僅研究卓越醫院）；作者指出該動態雖存在於各類服務業，但在任務變異極高與生死攸關的醫療現場更為極端（p. 68）。
2. **「授權」的雙面刃條件**：與一般服務業假設「授權必然提升服務補救品質」相反，當一線人員本就超負荷、且失誤高達 **91% 跨部門**時，缺乏主管在場支援的授權反而阻礙流程改善。
3. **第 1 家醫院觀察時數較高（34%）**：作者於 Note 11 說明各院行為模式高度一致且該院屬中段水準，未扭曲結論。

---

## 研究生教學重點與研究缺口 (Teaching Notes & Research Gaps)

### 教學切入點與情境故事
- **「偷別層樓的床單」故事**：一張故事圖講透一階 vs. 二階問題解決——當下看起來解決了問題、護理師很有成就感（7/9 受訪者），其實只是把問題轉移到別的部門並浪費 8% 工時。
- **反常識衝擊（Three Positive HR Attributes Backfire）**：「個人負責、追求單位效率、給予員工授權」聽起來都是管理教科書金科玉律，為什麼加在一起卻讓組織停止進步？這是研究生理解**系統動態（System Dynamics / Fix That Fails）**的絕佳案例。
- **與 [VanVaerenbergh2019](VanVaerenbergh2019-ServiceRecoveryJourney.md) 及 [Yu2025](Yu2025-AirlineServiceRecovery.md) 串聯**：前兩篇看企業「如何對外補救顧客」，這篇翻開企業內部黑盒子，解釋為何企業總是重蹈覆轍——做不好「對內流程補救（Process Recovery）」。

### 可延伸的研究缺口 (Research Gaps)
1. 服務補救與營運管理結合：如何將一線員工每日遭遇的「微失誤／權宜補救（Work-arounds）」與 **Postrecovery 流程改善溝通**（[VanVaerenbergh2019](VanVaerenbergh2019-ServiceRecoveryJourney.md)）串聯起來？
2. AI／數位回報系統能否降低二階問題解決的時間成本與人際心理障礙（讓「Noisy Complainer」不需直接面對脾氣差的跨部門同事即可通報系統問題）？

---

## 相關連結
- **核心概念**：[員工授權與彈性 (Employee Empowerment & Flexibility)](../concepts/employee-empowerment.md)｜[流程補救與組織學習 (Process Recovery & Organizational Learning)](../concepts/process-recovery-and-learning.md)
- **跨論文綜述**：[組織視角與多方服務補救綜述 (Organizational & Multi-Actor Service Recovery)](../syntheses/organizational-and-multiactor-recovery.md)
- **相關論文**：[VanVaerenbergh2019](VanVaerenbergh2019-ServiceRecoveryJourney.md)｜[Yu2025](Yu2025-AirlineServiceRecovery.md)
- **返回索引**：[知識庫索引 (Index)](../index.md)
