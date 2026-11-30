---
title: "A Model of Customer Satisfaction with Service Encounters Involving Failure and Recovery"
type: paper
cite_key: "Smith1999"
authors: ["Amy K. Smith", "Ruth N. Bolton", "Janet Wagner"]
year: 1999
venue: "Journal of Marketing Research, 36(3), 356-372"
subtopics: ["service-recovery-strategies", "justice-theory", "recovery-resource-fit", "failure-context"]
theories: ["Resource Exchange Theory", "Mental Accounting", "Prospect Theory", "Social Exchange / Equity Theory", "Disconfirmation of Expectations"]
methods: ["Mixed-design Scenario Experiment (2x2 between x 3x2x2x2 within)", "Survey (Restaurants N=355, Hotels N=549)", "Weighted Least Squares Regression"]
raw_pdf: "../../raw/papers/Smith1999-FailureRecoveryModel.pdf"
updated: 2026-11-30
---

# Smith1999: 服務失誤與補救之顧客滿意度模型 (A Model of Customer Satisfaction with Service Encounters Involving Failure and Recovery)

## 一句話白話核心 (Plain-Language Takeaway)
> 補救像一包資源：顧客要的是「與損失同類、份量相稱」的補償。實體或結果上的損失（訂房被取消）用錢與速度補得最有效；態度與過程上的損失（服務員冷落）用道歉與主動出面補得最有效。四項補救屬性透過三種公平感與期望落差，決定整場服務遭遇的滿意度。

## 基本資料與研究脈絡
- **引用資訊**：Smith, A. K., Bolton, R. N., & Wagner, J. (1999). A model of customer satisfaction with service encounters involving failure and recovery. *Journal of Marketing Research*, 36(3), 356–372.
- **研究問題**：(1) 以交換架構建立並檢驗服務失誤／補救遭遇的顧客滿意度模型；(2) 不同補救屬性在不同失誤情境下效果為何；(3) 提供管理者「失誤與補救如何配適」的準則（p. 357）。
- **研究缺口**：先前研究多為分類架構或相關性、軼事證據；尚無理論導向、同時納入**主動補救（organization-initiated）**與被動補救（customer-initiated）的模型，且未同時考慮公平感與期望落差（pp. 356–357）。
- **產業情境**：Study 1 餐廳，Study 2 飯店。

## 理論架構、模型與數學推導
- **核心理論基礎**：[公平理論 (Justice Theory)](../concepts/justice-theory.md)（三維）＋期望落差；再以資源交換（Foa & Foa）、心理帳戶（Thaler 1985）與展望理論（Kahneman & Tversky 1979）說明補救的「配適」。補救屬性概念見 [補救屬性與資源配適](../concepts/recovery-resource-fit.md)。
- **變數關係與假設**：
  - 失誤情境：Type（outcome 結果失誤 vs. process 過程失誤）、Magnitude（高 vs. 低）。
  - 補救屬性：Compensation（無／中／高折扣）、Response speed（即時／延遲）、Apology（有／無）、Initiation（組織主動／顧客抱怨後）。
  - 中介：Disconfirmation 與三種 Perceived Justice（Distributive、Procedural、Interactional）。
  - 依變數：Service encounter satisfaction。
- **概念模型圖**：

```mermaid
flowchart LR
    T["Failure Type<br/>(outcome / process)"] -.x.-> R
    M["Failure Magnitude<br/>(high / low)"] -.x.-> R
    R["Recovery Attributes<br/>Compensation · Speed · Apology · Initiation"] --> DJ["Distributive Justice"]
    R --> PJ["Procedural Justice"]
    R --> IJ["Interactional Justice"]
    DJ --> S["Service Encounter Satisfaction"]
    PJ --> S
    IJ --> S
    D["Disconfirmation"] --> S
```

- **關鍵數學式（Table 2，行內符號依原文）**：

$$DJUST = \gamma_{10} + \gamma_{11}TYPE + \gamma_{12}MAG + \gamma_{1,1\times2}TYPE\times MAG + \gamma_{13}CPM + \gamma_{14}CPH + \gamma_{1,1\times3}TYPE\times CPM + \gamma_{1,1\times4}TYPE\times CPH + \gamma_{1,2\times3}MAG\times CPM + \gamma_{1,2\times4}MAG\times CPH + \varepsilon_1$$

$$PJUST = \gamma_{20} + \gamma_{21}TYPE + \gamma_{22}MAG + \gamma_{2,1\times2}TYPE\times MAG + \gamma_{25}SPEED + \gamma_{2,1\times5}TYPE\times SPEED + \gamma_{2,2\times5}MAG\times SPEED + \varepsilon_2$$

$$IJUST = \gamma_{30} + \gamma_{31}TYPE + \gamma_{32}MAG + \gamma_{3,1\times2}TYPE\times MAG + \gamma_{36}APOL + \gamma_{37}INIT + \gamma_{3,1\times6}TYPE\times APOL + \gamma_{3,2\times6}MAG\times APOL + \gamma_{3,1\times7}TYPE\times INIT + \gamma_{3,2\times7}MAG\times INIT + \varepsilon_3$$

$$SESAT = \gamma_{40} + \gamma_{41}TYPE + \gamma_{42}MAG + \gamma_{4,1\times2}TYPE\times MAG + \gamma_{48}DISC + \beta_{41}DJUST + \beta_{42}PJUST + \beta_{43}IJUST + \varepsilon_4$$

- 另含自評重要性、忠誠、歸因、申訴／退出傾向等共變數（Table 4），未列入上式。

## 研究方法與實驗設計
- **設計**：2（失誤類型）× 2（失誤嚴重度）受試者間，搭配 3（補償）× 2（速度）× 2（道歉）× 2（主動）受試者內，共 24 種補救情境，每位受試者隨機評 8 種，類似聯合分析（conjoint）。
- **情境**：結果失誤為服務不可得（餐廳缺菜、飯店房型不符或超賣）；過程失誤為服務不專注（服務生不理人、櫃檯接電話）。事前測試確認高嚴重度的兩類失誤嚴重度相當。
- **補救操弄**：補償餐廳為 50%、20% 折扣與無，飯店為免一晚房費證明、50% 折價與無；延遲餐廳 15 分鐘、飯店 20 分鐘（Appendix）。
- **樣本**：Study 1 為 375 位商學院大學生（可用 355），團體施測；Study 2 為某國際連鎖中價位飯店的商務旅客，寄出 2,220 份，回收 602 份、退件 203 份，回收率 29.85%，可用 549 份。
- **量表與估計**：量表改編自 Oliver & Swan、Tax 等；Cronbach's alpha .88–.93。因異質變異數採加權最小平方法（WLS），對 96 種失誤／補救組合各自計算權重。巢狀模型 F 檢定支持補救屬性只透過期望落差與公平感間接影響滿意度。

## 核心發現與假設檢定結果
- **公平感與期望落差預測滿意度（H1，兩情境皆成立）**：滿意度方程式 $R^2$ 餐廳 .76、飯店 .78。係數（餐廳／飯店）：DISC .334／.301；DJUST .426／.432；PJUST .029／.040；IJUST .211／.179，皆 $p<.01$。三種公平感解釋超過 60% 的可解釋變異，分配公平佔比最大。
- **補救屬性對公平感（H2 至 H5，兩情境皆成立）**：補償→分配公平（餐廳 CPM 1.220、CPH 1.919；飯店 1.350、2.040）；速度→程序公平（2.253／2.654）；道歉→互動公平（1.379／1.360）；組織主動→互動公平（.765／.491）。配對的補救屬性解釋力通常至少是其他屬性總和的兩倍。
- **失誤類型調節（H6）**：H6a（補償對結果失誤更有效）兩情境成立，飯店為弱支持（p = .16）。H6b 至 H6d（速度對結果失誤、道歉與主動對過程失誤更有效）**飯店成立、餐廳不成立**，H6d 飯店為弱支持（p = .11）。
- **失誤嚴重度調節（H7）**：H7b（速度）兩情境成立（餐廳 p < .10）；H7a（補償）飯店成立，**餐廳方向相反**（嚴重度高時補償效果更大）；H7c、H7d（道歉、主動）兩情境皆不成立。
- **整體**：16 項假設的交互作用中 8 項成立；未假設的 32 項交互作用只有 2 項顯著。
- **補救前滿意度**：過程失誤比結果失誤更不滿意（餐廳 2.35 vs 2.87；飯店 2.01 vs 2.33）；高嚴重度比低嚴重度更不滿意（餐廳 2.23 vs 2.98；飯店 1.68 vs 2.69）。

## 邊界條件與研究限制 (Boundary Conditions & Limitations)
- 研究為情境實驗與問卷，並非真實補救事件；失誤只含兩類、嚴重度只有兩個水準，道歉與主動的調節效果可能因此未被偵測（p. 370）。
- Study 1 受試者為大學生，近半數有餐廳工作經驗，可能較有同理心且對折扣較敏感（p. 370, 註 19）；Study 2 為單一連鎖的商務旅客。
- 餐廳情境補償效果「嚴重度高時反而更大」，作者以過度獎賞導致不安（Austin & Walster 1974）解釋，屬推測，並暗示補償效果可能呈倒 U 形。
- 作者自陳可延伸的屬性：解釋、與再購綁定的補償形式、歸因（locus、controllability）。

## 研究生教學重點與研究缺口 (Teaching Notes & Research Gaps)
- **教學切入點**：把補救看成一包資源，餐廳缺菜用折扣與速度，服務生冷落用道歉與主動。管理實務含意是過程失誤時，免費的道歉與主動出面有時使額外金錢補償顯得多餘（p. 369）。
- **與 Yu2025 對照**：Smith1999 沒有把 Informational Justice 獨立出來，且未納入「解釋」這個補救屬性，正是 [Yu2025](Yu2025-AirlineServiceRecovery.md) 所補的缺口。
- **與 Tucker2003、Tronvoll2019 對照**：本篇以顧客單方視角、實驗控制；[Tronvoll2019](Tronvoll2019-CoRecovery.md) 則從顧客敘述中看到多位員工與顧客共同整合資源。
- **可延伸缺口**：納入解釋與歸因；真實補救事件的驗證；顧客對補救的參與程度（Co-recovery）。

## 相關連結
- **核心概念**：[公平理論](../concepts/justice-theory.md)｜[補救屬性與資源配適](../concepts/recovery-resource-fit.md)
- **相關論文**：[VanVaerenbergh2019](VanVaerenbergh2019-ServiceRecoveryJourney.md)｜[Yu2025](Yu2025-AirlineServiceRecovery.md)｜[Tronvoll2019](Tronvoll2019-CoRecovery.md)
- **返回索引**：[知識庫索引 (Index)](../index.md)
