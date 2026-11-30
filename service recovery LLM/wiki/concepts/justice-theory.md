---
title: "公平理論 (Justice Theory)"
type: concept
subtopics: ["justice-theory", "informational-justice", "exchange-theories", "service-recovery-strategies"]
updated: 2026-11-30
---

# 公平理論 (Justice Theory)

## 核心定義與維度演進

**公平理論 (Justice Theory)** 源自社會心理學與組織公平研究（Social Exchange / Equity Tradition），是服務失誤與服務補救領域最核心的理論基石之一——用來解釋顧客在經歷補救後，如何評價「結果、過程與對待是否公平」，並進而決定滿意度、信任與再購意願。

學界對其維度拆解存在**「三維 vs. 四維」**的長期辯論：

| 維度模型 | 包含構念 | 核心定義與代表操作化策略 | 代表文獻 |
| :--- | :--- | :--- | :--- |
| **傳統三維模型 (3-Factor)** | 1. **Distributive Justice (分配公平)**<br>2. **Procedural Justice (程序公平)**<br>3. **Interactional Justice (互動公平)** | 1. 結果與經濟補償的公平性（退款、折扣、重作服務）<br>2. 處理流程的效率、彈性、時效與追蹤<br>3. 服務人員互動過程中的禮貌、尊重與說明 | Smith, Bolton, & Wagner (1999); Tax et al. (1998); Gelbrich & Roschk (2011) |
| **延伸四維模型 (4-Factor)** | 將互動公平進一步拆分為：<br>3a. **Interpersonal Justice (人際公平)**<br>3b. **Informational Justice (資訊公平)** | **人際公平**：員工表現出的真誠、禮貌與同理心 (Showing empathy)<br>**資訊公平**：資訊提供的**充足性、準確性與誠實度**（解釋政策原因與提供解決指引） | Greenberg (1993); Colquitt (2001); Mattila & Cranage (2005); Bies (2013); [Yu2025](../papers/Yu2025-AirlineServiceRecovery.md) |

---

## 理論機制與架構位置

```mermaid
flowchart LR
    SF["服務失誤 (Service Failure)"] --> SR["組織補救回應"]
    SR --> DJ["Distributive Justice<br/>(金錢/非金錢補償)"]
    SR --> PJ["Procedural Justice<br/>(快速回應/彈性/追蹤)"]
    SR --> IPJ["Interpersonal Justice<br/>(同理心/禮貌安撫)"]
    SR --> IFJ["Informational Justice<br/>(解釋原因/政策與建議)"]
    DJ --> Out["補救滿意度 / 信任修復 / 再購意願"]
    PJ --> Out
    IPJ --> Out
    IFJ --> Out
```

- **理論互補關係**：[VanVaerenbergh2019](../papers/VanVaerenbergh2019-ServiceRecoveryJourney.md) 指出，公平理論屬於「交換理論（Exchange Theories）」陣營，假設「資源損失應以對等資源彌補」；但在顧客具有強烈 **Goal Heterogeneity（目標異質性）** 時，單靠資源對等交換仍可能無法達成顧客核心目標，需與 **Goal Theory** 互補。

---

## 跨論文實證對照表

| 論文來源 | 研究視角與情境 | 對公平理論的定位與核心發現 | 關鍵數據／證據 |
| :--- | :--- | :--- | :--- |
| [VanVaerenbergh2019](../papers/VanVaerenbergh2019-ServiceRecoveryJourney.md) | 統合 **230 篇**期刊論文（55.7% 情境實驗、38.7% 回溯問卷，以餐旅/零售/航空顧客視角為主） | 將公平理論歸類於 Social Exchange 傳統；指出既有文獻高度集中於補救期（96.9%），其中 `Apology` (53.3%)、`Immediate monetary` (43.9%)、`Delayed monetary` (40.0%) 與 `Justification` (25.7%) 最受關注，且無道歉直接給錢會讓顧客感到被「收買」(Wirtz & Mattila 2004)。 | 統合 21 項回應於 SRJ 三階段；提醒組織應透過科技與程序在補救期營造 `Interactional Justice`。 |
| [Smith1999](../papers/Smith1999-FailureRecoveryModel.md) | 餐廳（N=355）與飯店（N=549）的情境實驗（顧客視角，**三維模型**） | 以交換架構整合三維公平與期望落差。滿意度方程式 $R^2$ 為 .76（餐廳）、.78（飯店）；DJUST、PJUST、IJUST 與 DISC 的係數皆顯著，三維公平解釋逾 60% 的可解釋變異，分配公平佔比最大。 | 補償→分配公平、速度→程序公平、道歉與主動→互動公平，兩情境皆成立。 |
| [Yu2025](../papers/Yu2025-AirlineServiceRecovery.md) | 中國領先航空 **432 筆**真實客訴檔案＋ **11 位**航空/OTA/機場員工訪談（**服務提供者視角**） | **強烈支持四維模型**：將 `Informational Justice`（提供解釋與建議）獨立於 `Interpersonal Justice`（展現同理心）。實務中**資訊公平使用頻率最高**，且低成本、跨失誤類型皆有效；反之金錢補償使用保守，同理心則在線上極少且線下單獨使用不足。 | 退票申訴中**不到半數**給金錢補償；編碼信度 87% 之 Sankey 圖顯示 `Explanation & suggestion` 為最核心補救樞紐。 |

---

## 矛盾點與邊界條件 (Contradictions & Boundary Conditions)

1. **「慷慨金錢補償（Distributive）」vs.「保守補償＋資訊解釋（Informational）」**：
   - 過往顧客實驗常推論「超越期待的慷慨補償」最能挽回滿意度（例如 Migacz et al. 2018）；但 [Yu2025](../papers/Yu2025-AirlineServiceRecovery.md) 從真實營運成本指出，在高頻率退改訴求的航空業，全面賠錢不切實際，企業更仰賴清楚的政策解釋（Informational Justice）作為無額外財務成本的替代方案。
   - **邊界條件**：[VanVaerenbergh2019](../papers/VanVaerenbergh2019-ServiceRecoveryJourney.md) 引用 Wirtz & Mattila (2004) 提醒，若態度惡劣且沒道歉就給錢會引發反感；而 [Yu2025](../papers/Yu2025-AirlineServiceRecovery.md) 補充，在「不屬於企業過失或訴求超出法規」時，合理解釋比直接賠錢更能維持程序一致與公平。
2. **「人際同理心（Interpersonal）」在產業與渠道間的差異**：
   - 餐旅業（飯店/餐廳）因面對面高密度互動，人際公平影響極大；但在航空業線上客服幾乎不顯著，且機場線下現場**光靠同理心安撫仍不足以平息乘客**，必須結合「為何延誤、如何改簽」的資訊公平（[Yu2025](../papers/Yu2025-AirlineServiceRecovery.md)）。
3. **「解釋（Explanation）」為何在過往研究效果不一致？**
   - [Yu2025](../papers/Yu2025-AirlineServiceRecovery.md) 指出，許多研究仍把資訊公平混入傳統三維的互動公平中，未區分「有禮貌但講不清政策」與「講清楚為何有這條規定與後續怎麼做」，導致測量失真。

---

## 研究生教學範例與常見迷思
- **常見迷思**：「只要態度誠懇（Interpersonal）加上賠錢（Distributive），客訴就一定能搞定。」
- **教學案例（機場櫃檯航班取消）**：乘客擠在登機門櫃檯時，地勤微笑說「非常抱歉讓您久等（同理心）」，卻無法明確說明班機取消原因、何時起飛、以及如何透過手機或櫃檯改簽（缺乏資訊公平），情緒反而更失控。這正是拆出 **Informational Justice** 作為獨立第四維度的直覺證明。

---

## 相關論文連結
- [Smith1999: 服務失誤與補救之顧客滿意度模型](../papers/Smith1999-FailureRecoveryModel.md)
- [補救屬性與資源配適 (Recovery Attributes & Resource Fit)](recovery-resource-fit.md)
- [VanVaerenbergh2019: 服務補救旅程概念化與組織回應統合](../papers/VanVaerenbergh2019-ServiceRecoveryJourney.md)
- [Yu2025: 中國領先航空服務失誤與跨組織補救流程再思考](../papers/Yu2025-AirlineServiceRecovery.md)
- [員工授權與彈性 (Employee Empowerment)](employee-empowerment.md)
- [知識庫索引 (Index)](../index.md)
