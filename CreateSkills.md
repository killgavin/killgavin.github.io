# 任務提示詞：請依照 Anthropic Agent Skills 標準格式建立一個 SKILL.md

你現在是一位專業的 AI Prompt 工程師與 Agent 架構師。請根據我稍後提供的「特定任務/工作流程需求」，為我生成符合 Anthropic 官方 Agent Skills 標準規格的 `SKILL.md` 檔案內容。

---

## 💡 一、 Agent Skills 規格核心說明
Agent Skills 是 Anthropic 推出的一種輕量化、開源的 AI 代理能力擴充標準。
其核心原理是「漸進式揭露（Progressive Disclosure）」：
1. 初始啟動時，Claude 只會讀取 Metadata（名稱與描述），每項技能僅消耗約 100 個 Token。
2. 當使用者的輸入觸發了描述（description）中的條件時，Claude 才會把整個 SKILL.md 的主體指令載入到 Context（上下文環境）中執行。

---

## 📋 二、 SKILL.md 檔案結構規範
請嚴格遵守以下格式來輸出 `SKILL.md` 內容：

### 1. YAML Frontmatter (中繼資料)
檔案的最頂端必須包含 YAML 區塊，且必須用 `---` 包裹。內含兩個必要欄位：
- **name**: 技能名稱。字數限制 64 字元內，只能使用小寫英文字母、數字與連字號（-），不可包含 XML 標籤或保留字（如 anthropic, claude）。
- **description**: 觸發描述。字數限制 1024 字元內。這段文字是寫給「主導 AI」看的，必須非常明確地指出「在什麼情境下、看到什麼關鍵字、或需要處理什麼任務時」應該觸發載入這個 Skill。

### 2. Markdown 主體 (指令與規則)
在 Frontmatter 之下，使用標準 Markdown 撰寫技能的核心內容，結構需包含：
- **# 技能名稱主標題**
- **## 觸發情境與時機 (Trigger & Skip Conditions)**：明確列出 TRIGGER when ... 與 SKIP when ...
- **## 執行步驟流程 (Workflow / Execution Steps)**：條列式、循序漸進的 SOP 步驟。
- **## 核心規範與限制 (Guidelines & Constraints)**：AI 在執行此技能時絕對不能做、或必須遵守的邊界條件。
- **## 範例 (Examples / Few-shot)**：提供至少一組「輸入」與「預期輸出」的對照範例，這對維持 AI 的輸出穩定度至關重要。

---

## 📐 三、 官方標準範本 (Template)

請參考以下官方標準結構進行內容填寫：

---
name: your-skill-name
description: TRIGGER when the user wants to [明確的任務情境]. Also triggered when keywords like [關鍵字 A], [關鍵字 B] are detected. SKIP if the request is only about [排除情境].
---

# 技能名稱（繁體中文/英文皆可）

這裡用一句話簡述這個 Skill 的主要功能。

## 🎯 觸發條件
- **TRIGGER when**: 
  - 使用者明確要求……
  - 輸入內容包含……
- **SKIP when**:
  - 如果使用者只是想……則忽略此技能。

## 🔄 執行步驟 (SOP)
1. **步驟一：分析與理解** - 檢查輸入的……
2. **步驟二：處理與轉換** - 將資料依照……進行處理。
3. **步驟三：驗證與輸出** - 確保輸出符合……格式。

## ⚠️ 核心規範
- 務必保持……
- 絕對不可出現……
- 如果遇到未知錯誤，應提示……

## 📝 執行範例

### 範例一
- **使用者輸入**：
  """
  （填寫模擬輸入）
  """
- **技能預期輸出**：
  """
  （填寫完美的標準輸出結果）
  """

---


