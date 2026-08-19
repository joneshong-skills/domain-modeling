# domain-modeling

在設計過程中主動建立並打磨專案的領域模型（domain model），而非單純查閱既有詞彙。

## 這個 skill 做什麼

- 挑戰與既有 `CONTEXT.md` 衝突或重疊的術語
- 把模糊 / 一詞多義的用語收斂成精確的 canonical term
- 用具體的 edge-case 場景壓力測試領域關係是否成立
- 對照 code 實際行為，發現宣稱行為與實作不符時當場點出
- 術語一旦定案立刻寫進 `CONTEXT.md`，不批次處理

## Active vs Passive 的區分

「讀 `CONTEXT.md` 取詞彙再寫 code」是任何 skill 都能做的被動一行習慣，**不算**使用本 skill。
本 skill 專門處理「改動模型」本身 —— 挑戰術語、發明場景、寫下決策 —— 而不是「消費」既有模型。
只有查表取名的場景，不需要呼叫本 skill。

## 產出物

| 檔案 | 用途 |
|------|------|
| `CONTEXT.md` | 詞彙表（glossary），只含專案獨有概念，定義精簡 |
| `docs/adr/` | 架構決策紀錄，一決策一檔 |
| `CONTEXT-MAP.md` | 多 bounded context 時，記錄跨界關係與轉譯 |

三者皆為 lazy creation —— 只在真的有術語 / 決策 / 跨界關係要記錄時才建檔，不預先搭空殼。

## ADR 記錄門檻

只有三條件**全數**成立才值得寫 ADR，缺一即跳過：

1. **難以逆轉**（Hard to reverse）—— 之後要改代價高，不是隨手可翻的決定
2. **缺乏脈絡會意外**（Surprising without context）—— 未來讀者會合理疑問「為何這樣做」
3. **真實 trade-off 的結果**（Real trade-off）—— 存在真正的替代方案且各有代價

ADR 可以短到一段話，價值在於記下「*確實做了這個決定*」與「*為何*」，不是格式完整度。

## 容易混淆的兩件事

- **跨 session 記憶系統**：記的是「關於工作方式」的事實 —— 使用者偏好、事故教訓、專案進度。
  本 skill 記的是「關於領域本身」的事實 —— 這個專案裡某個詞精確指什麼。兩者不重疊：
  不把領域詞彙塞進記憶系統，也不把工作偏好塞進 `CONTEXT.md`。
- **Event sourcing**（raw events 為事實源、read model 可重建）：管的是 runtime 資料架構模式；
  本 skill 管的是這些 event 命名背後的靜態設計語彙（`CONTEXT.md` / ADR），兩者互補、不互相取代。
