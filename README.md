# Vibe Requirements — 需求探索助手

把模糊的產品想法，逐步整理成 AI 或工程師可執行的需求文件。本專案是一個 Agent Skill，不是可執行的應用程式或套件；核心內容是 `SKILL.md` 的對話流程，搭配 `references/` 中的方法論參考資料。

## 用一個情境試跑

以「尖峰時段的餐廳候位」為例，先讓助手依 [CARNET 訪談提綱](references/carnet.md) 釐清誰在登記、何時通知，以及過號怎麼處理。再用 [EARS 驗收規則](references/ears.md) 檢查規格，確認每個條件都有可觀察的結果。

> 若需求涉及客戶、合約或內部系統，請先用虛構名稱與測試資料替代。交付前請負責人核對權限、例外流程與驗收標準。

### 把「過號」變成可以驗收的規則

先問店員「如果客人剛好在截止時間回來，還能入座嗎？」假設店員選擇保留五分鐘，**到截止時間就過號**。依 [EARS 原作者的句型](https://alistairmavin.com/ears/)，把狀態、事件和系統回應分開寫。

- 當店員首次呼叫候位號碼時，系統應記錄叫號時間，並顯示五分鐘後的截止時間。
- 在尚未過號的狀態下，若店員再次叫號，系統應沿用第一次的截止時間。
- 若截止時間已到且未完成報到，系統應將號碼標為「已過號」。

拿 `18:30:00` 首次叫號、`18:33:00` 再次叫號的測試資料，分三次獨立驗收。每次都從相同的候位狀態開始。

| 嘗試報到的時間 | 預期狀態 |
| --- | --- |
| `18:34:59` | 可報到 |
| `18:35:00` | 已過號 |
| `18:35:01` | 已過號 |

若店員認為第二次叫號應重新計時，先改第二條規則，再重算三筆預期結果。

## 功能亮點

- **接住模糊想法**：用 CARNET 框架釐清限制、期待、角色、需求來源、經驗與信念。
- **判斷系統複雜度**：把產品定位到 Lv1～Lv5，避免過度設計或設計不足。
- **分層整理產品思考**：從戰略層、範圍層、結構層、框架層到表現層，依序補齊盲點。
- **產出 User Story**：把探索結果轉成角色、功能、價值與可驗證的驗收標準。
- **用 EARS 檢查需求品質**：用固定句型補上觸發條件、系統行為與異常處理。
- **輸出可交付的 Markdown 文件**：整理成可以交給 AI 或工程師開始開發的需求文件。

## 安裝與使用方式

### 需求

- 無程式相依、無需建置。
- 需要一個支援載入 `SKILL.md` Agent Skill 格式的 AI agent 環境。

### 安裝

把本 repo clone 或複製到你的 agent 會掃描的 skills 目錄，並確認目錄中直接包含 `SKILL.md` 與 `references/`。

以 Claude Code 的使用者級 skills 目錄為例：

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/tboydar/vibe-requirements-soking1010.git ~/.claude/skills/vibe-requirements
```

若只想在單一專案中使用，也可以放到該專案的 `.claude/skills/vibe-requirements/`。其他 agent 環境若有不同的 skills 目錄，請依該工具的文件調整安裝位置；安裝後如有需要，重新載入或重啟 agent。

### 使用

用自然語言描述還很模糊的產品想法，例如：

- 「我想做一個幫餐廳管理候位的系統，從哪裡開始？」
- 「我有一個 idea，幫我整理成可以交給 AI 開發的規格。」
- 「幫我評估這個產品大概需要多複雜的系統。」

若 agent 支援手動選擇 skill，請選擇 `vibe-requirements`。探索過程中，它會一次只問一個關鍵問題，並依狀態在需求訪談、複雜度判斷、產品分層、User Story 與 EARS 檢查之間切換。

## 輸出內容

探索完成後，會產出一份 Markdown 需求文件，包含：

1. 產品概述
2. 複雜度評估
3. 核心 User Stories（含驗收標準）
4. 系統架構建議
5. Edge Cases 清單
6. EARS 格式需求

## 專案結構

| 路徑 | 內容 |
| --- | --- |
| [`SKILL.md`](SKILL.md) | Agent Skill 主文件；定義觸發時機、角色、五階段工作流程、輸出格式與對話風格。 |
| [`references/carnet.md`](references/carnet.md) | CARNET 需求訪談框架與引導問題。 |
| [`references/complexity-levels.md`](references/complexity-levels.md) | Lv1～Lv5 數位空間複雜度層級、案例與判斷問題。 |
| [`references/product-layers.md`](references/product-layers.md) | 數位產品五個思考層級，以及從上往下思考的順序。 |
| [`references/ears.md`](references/ears.md) | EARS 五種需求句型、範例、組合方式與自我檢查清單。 |
| [`references/architecture.md`](references/architecture.md) | 三層架構比喻、五大設計原則，以及不同複雜度下的架構建議。 |

## 設定說明

本專案沒有額外設定檔。skill 名稱、描述與適用時機寫在 `SKILL.md` 開頭的 YAML frontmatter；`SKILL.md` 會以相對路徑引用 `references/` 下的文件。若要搬移或重新命名檔案，請同步更新這些相對路徑，並保持 `SKILL.md` 與 `references/` 位於同一層級。

## 常見問題

### 這是程式庫或應用程式嗎？

不是。它是一組給 AI agent 使用的需求探索指令與參考資料，本身沒有可執行入口、測試或建置流程。

### 需要手動閱讀 `references/` 嗎？

一般不需要。`SKILL.md` 已在各階段標明要參考的文件；直接閱讀這些文件也可以幫助你理解背後的方法論。

### 支援哪些語言？

`SKILL.md` 指定預設使用繁體中文對話，除非使用者使用其他語言。

### 為什麼 agent 沒有讀到參考文件？

請確認 `references/` 與 `SKILL.md` 位於同一層級，且 `references/` 內的檔名沒有被重新命名。

## 授權

本 repo 目前未附 `LICENSE` 檔案；若要重用或散布，請先向 repo owner 確認授權。
