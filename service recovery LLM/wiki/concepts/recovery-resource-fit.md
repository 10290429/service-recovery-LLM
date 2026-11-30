---
title: "補救屬性與資源配適 (Recovery Attributes & Resource Fit)"
type: concept
subtopics: ["service-recovery-strategies", "recovery-resource-fit", "justice-theory", "failure-context"]
updated: 2026-11-30
---

# 補救屬性與資源配適 (Recovery Attributes & Resource Fit)

## 核心定義

把服務補救視為一包可組合的資源（a bundle of resources），包含補償（Compensation）、回應速度（Response speed）、道歉（Apology）、補救啟動者（Initiation）等屬性。**資源配適**指補救資源應與顧客所受損失的類型與份量相稱：經濟損失以經濟資源補、社會性損失以社會資源補（[Smith1999](../papers/Smith1999-FailureRecoveryModel.md)，源自 Foa & Foa 的資源交換理論與 Thaler 的心理帳戶）。

---

## 理論機制

```mermaid
flowchart LR
    F["失誤情境<br/>Type: outcome / process<br/>Magnitude: high / low"] --> Fit{"補救資源是否配適？"}
    Fit -->|"結果失誤 (經濟損失)"| E["補償 + 速度<br/>→ 分配公平、程序公平"]
    Fit -->|"過程失誤 (社會損失)"| S["道歉 + 主動出面<br/>→ 互動公平"]
    E --> Sat["補救滿意度"]
    S --> Sat
```

- 配適屬性解釋力通常至少是其他屬性總和的兩倍（[Smith1999](../papers/Smith1999-FailureRecoveryModel.md)）。
- 嚴重度的作用：補償與速度在嚴重度低時邊際效果較大（飯店情境成立），餐廳情境補償的方向相反。

---

## 跨論文實證對照表

| 論文來源 | 研究視角與情境 | 與補救屬性相關的發現 |
| :--- | :--- | :--- |
| [Smith1999](../papers/Smith1999-FailureRecoveryModel.md) | 餐廳 N=355、飯店 N=549 的情境實驗 | 補償→分配公平、速度→程序公平、道歉與主動→互動公平，兩情境皆成立；失誤類型的調節在飯店較完整成立，在餐廳只有補償成立。 |
| [VanVaerenbergh2019](../papers/VanVaerenbergh2019-ServiceRecoveryJourney.md) | 230 篇文獻統合 | 補救期研究集中於道歉（53.3%）、即時金錢補償（43.9%）、延遲金錢補償（40.0%）等，並提醒無道歉直接給錢會讓顧客感到被收買。 |
| [Yu2025](../papers/Yu2025-AirlineServiceRecovery.md) | 航空 432 筆客訴＋11 場訪談 | 真實營運中資訊公平（提供解釋與建議）使用頻率最高，金錢補償保守；Smith1999 的屬性清單未含「解釋」。 |

---

## 矛盾點與邊界條件
1. **補償是否「越多越好」**：Smith1999 的飯店結果顯示嚴重度低時，中度補償相對高度補償的效果更大，顯示邊際報酬遞減；餐廳則相反。作者以過度獎賞的不安與學生樣本差異解釋，屬推測。
2. **情境差異**：失誤類型的調節效果在餐廳只有補償成立，在飯店多數成立，顯示樣本與情境會改變結論。
3. **屬性清單不完整**：Smith1999 未含解釋，Yu2025 顯示解釋在實務上最常用，兩者合讀可看出實驗屬性與營運策略的落差（綜合推論，待驗證）。

---

## 教學範例與常見迷思
- **迷思**：「補償越慷慨越能挽回顧客。」
- **範例**：飯店櫃檯員工接電話晾著客人（過程失誤），立刻道歉並主動處理，往往比再送折扣更對症；房間被超賣（結果失誤），則是房費補償與迅速改訂的效果更大。

---

## 相關論文與綜述連結
- [Smith1999](../papers/Smith1999-FailureRecoveryModel.md)｜[VanVaerenbergh2019](../papers/VanVaerenbergh2019-ServiceRecoveryJourney.md)｜[Yu2025](../papers/Yu2025-AirlineServiceRecovery.md)
- [公平理論 (Justice Theory)](justice-theory.md)
