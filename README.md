# AI 知識庫框架 (ai-kb-framework)

## TL;DR — 三步快速開始

1. 複製 `.ai-kb/` 資料夾到你的專案根目錄
2. 將 `CLAUDE.md.template` 的內容貼到你的 `CLAUDE.md`
3. 把延伸模組放進 `.ai-kb/extensions/` — 完成，即插即用

---

## 這是什麼？

**ai-kb-framework** 是一個通用的 AI 知識庫框架，讓 AI 助手（如 Claude）在執行任務時能夠：

- 遵循結構化的工作流程，而非憑記憶即興發揮
- 透過原子知識單元累積領域知識，避免幻覺
- 自動偵測重複模式並將其轉化為可複用的 Skill
- 以延伸模組的方式熱插拔新能力，無需修改核心框架

框架的核心理念：**AI 不應該猜測，應該查閱；不應該跳步，應該按流程。**

---

## 核心系統

### 原子記憶 (Atomic Memory)

知識以最小可組合單元儲存，每個原子檔案專注單一概念。原子之間透過引用連結，組合成完整的知識網路。這確保知識不重複、易更新、可追溯。

### 自我成長 (Self-Growth)

框架具備自我進化機制：
- **Skill 自動偵測**: 重複操作（≥3 次）自動轉化為 Skill
- **自我修正記錄**: 每次錯誤與修正都被記錄，避免重蹈覆轍
- **知識衰退管理**: 過時知識被標記並歸檔，保持知識庫鮮活

### 分類系統 (Classification)

每個產出物（artifact）依據其特徵被分類，決定：
- 需要載入哪些原子知識
- 需要多深的驗證層級
- 適用哪個工作流程

### 記憶生命週期 (Memory Lifecycle)

```
建立 → 使用 → 驗證 → 更新 → 歸檔
```

知識不是靜態的。每個原子知識都有版本、最後使用時間、信心等級，確保 AI 永遠使用最新、最準確的資訊。

---

## 檔案結構

```
.ai-kb/
├── INDEX.md                          # 入口文件 — 所有任務從這裡開始
├── core/                             # 核心引擎（不可修改）
│   ├── artifact-classifier.md        # 產出物分類器
│   ├── hallucination-guard.md        # 幻覺防護與風險分級
│   ├── error-recovery.md             # 錯誤恢復協議（最多 3 輪）
│   └── memory-lifecycle.md           # 記憶生命週期管理
├── atoms/                            # 原子知識庫
│   ├── {domain}/                     # 依領域分類的知識原子
│   │   ├── {concept}.md              # 單一概念的原子知識
│   │   └── ...
│   └── ...
├── extensions/                       # 延伸模組（熱插拔）
│   ├── {extension-name}/             # 每個延伸模組一個資料夾
│   │   ├── extension.json            # 模組元資料與觸發詞
│   │   ├── atoms/                    # 模組專屬原子知識
│   │   └── workflows/               # 模組工作流程（狀態機）
│   └── ...
├── skills/                           # Skill 系統
│   ├── registry.md                   # Skill 登錄表
│   ├── creation-guide.md             # Skill 建立指南
│   └── templates/                    # Skill 範本
│       ├── verify-skill-template.md  # 驗證型 Skill 範本
│       └── action-skill-template.md  # 動作型 Skill 範本
├── templates/                        # 通用範本
│   ├── atom-template.md              # 原子知識範本
│   ├── workflow-template.md          # 工作流程範本
│   └── extension-scaffold/           # 延伸模組腳手架
│       ├── extension.json
│       ├── atoms/
│       └── workflows/
└── workspace/                        # 工作區（暫存，不進版控）
    ├── session/                      # 當前會話暫存
    ├── staging/                      # 錯誤恢復暫存
    ├── reports/                      # 產出報告
    └── benchmarks/                   # 效能基準
```

---

## 使用指南

### 步驟 1：取得框架

```bash
git clone https://github.com/holylight1979/ai-kb-framework.git
```

### 步驟 2：複製知識庫到你的專案

將 `.ai-kb/` 整個資料夾複製到你的專案根目錄：

```bash
cp -r ai-kb-framework/.ai-kb /path/to/your-project/
```

### 步驟 3：設定 CLAUDE.md

將 `CLAUDE.md.template` 的內容複製到你專案的 `CLAUDE.md`（或追加到現有內容之後）：

```bash
cat ai-kb-framework/CLAUDE.md.template >> /path/to/your-project/CLAUDE.md
```

這是最關鍵的步驟 — `CLAUDE.md` 中的強制性指令會驅動 AI 自動使用知識庫。

### 步驟 4：安裝或建立延伸模組

將延伸模組放入 `.ai-kb/extensions/` 即可。框架支援熱插拔，無需額外設定。

---

## 建立新的延伸模組

### 第 1 步：複製腳手架

```bash
cp -r .ai-kb/templates/extension-scaffold/ .ai-kb/extensions/my-extension/
```

### 第 2 步：填寫 extension.json

```json
{
  "name": "my-extension",
  "version": "1.0.0",
  "description": "我的延伸模組",
  "keywords": {
    "triggers": ["關鍵詞1", "關鍵詞2"],
    "file_patterns": ["*.py", "*.js"]
  },
  "execution": {
    "mode": "STANDALONE",
    "priority": 100
  },
  "workflows": {
    "default": "workflows/main-workflow.md"
  },
  "classifier": {
    "tags": [],
    "risk_rules": [{ "default": "LOW" }]
  }
}
```

完整欄位說明見 `.ai-kb/core/extension-spec.md`。

- `keywords.triggers`: 使用者指令中出現這些詞彙時，此模組會被啟動
- `execution.mode`: 執行模式（STANDALONE / PIPELINE / PARALLEL / CONDITIONAL）
- `workflows.default`: 預設工作流程路徑

### 第 3 步：撰寫原子知識

參照 `.ai-kb/templates/atom-template.md`，在 `atoms/` 下建立知識檔案。每個檔案專注單一概念：

```markdown
---
id: unique-atom-id
domain: my-domain
confidence: 0.9
last-verified: 2026-01-01
---

# 概念名稱

## 定義
精確的定義

## 規則
- 規則 1
- 規則 2

## 範例
具體範例

## 參考
- 來源連結
```

### 第 4 步：撰寫工作流程

參照 `.ai-kb/templates/workflow-template.md`，在 `workflows/` 下建立狀態機定義：

```markdown
# 工作流程名稱

## 狀態機

INIT → READ → CLASSIFY → PROCESS → VERIFY → COMPLETE

## 狀態定義

### INIT
- 進入條件: 觸發詞匹配
- 動作: 載入延伸模組設定
- 轉移: → READ

### READ
- 動作: 讀取所有輸入來源
- 轉移: → CLASSIFY
...
```

### 第 5 步：放入 extensions/ — 完成

將整個資料夾放入 `.ai-kb/extensions/`，框架會自動偵測並載入。

---

## 執行模式

### 獨立模式 (Standalone)

單一延伸模組獨立執行，適用於大多數場景。

```
使用者指令 → 匹配延伸模組 → 執行 workflow → 產出結果
```

### 管線模式 (Pipeline)

多個延伸模組依序執行，前一個的產出作為後一個的輸入。

```
使用者指令 → 模組A → 模組B → 模組C → 最終產出
```

### 並行模式 (Parallel)

多個延伸模組同時執行，各自獨立產出。

```
使用者指令 → ┬─ 模組A → 產出A
             ├─ 模組B → 產出B
             └─ 模組C → 產出C
```

### 條件模式 (Conditional)

根據分類結果，選擇性執行特定延伸模組。

```
使用者指令 → 分類器 → 條件判斷 → 選擇模組 → 執行 → 產出
```

---

## 範例延伸模組

框架提供一個範例延伸模組 `example-code-review`，展示完整的延伸模組結構：

```
.ai-kb/extensions/example-code-review/
├── extension.json              # 觸發詞: "review", "審查", "code review", "CR"
├── atoms/
│   ├── review-principles.md    # 審查原則（可讀性、安全性、可維護性）
│   ├── common-bugs.md          # 常見錯誤模式
│   └── naming-conventions.md   # 命名慣例
├── workflows/
│   └── review-workflow.md      # 審查流程狀態機
└── reference/
    └── severity-levels.md      # 嚴重程度定義
```

可作為建立自己延伸模組的參考。

---

## 授權條款

MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
