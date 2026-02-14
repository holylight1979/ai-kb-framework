# 延伸模組規格定義

> 本文件定義 extension.json 的完整結構。
> AI 載入延伸模組時必須 Read 本文件以理解欄位語義。
> 人類開發者建立新延伸模組時亦以本文件為準。

## extension.json 完整欄位參照

| 欄位 | 型別 | 必填 | 說明 |
|------|------|------|------|
| `name` | string | 必填 | 延伸模組唯一識別名（英文小寫 + 連字號） |
| `version` | string | 必填 | 語意化版本號 (semver) |
| `description` | string | 必填 | 一行描述此延伸模組的用途 |
| `keywords.triggers` | string[] | 必填 | 使用者指令中觸發此延伸模組的關鍵詞 |
| `keywords.file_patterns` | string[] | 選填 | 檔案 glob 模式，用於 CONDITIONAL 模式 |
| `execution.mode` | enum | 必填 | STANDALONE / PIPELINE / PARALLEL / CONDITIONAL |
| `execution.priority` | int | 選填 | 優先級（數字越小越高，預設 100） |
| `execution.depends_on` | string[] | 選填 | PIPELINE 模式下的前置延伸模組名稱 |
| `classifier.tags` | object[] | 選填 | 工件特徵標籤定義，供 artifact-classifier 使用 |
| `detector.patterns` | object[] | 選填 | 問題模式定義，供 pattern-detector 使用 |
| `risk_rules` | object[] | 選填 | 風險分類規則，供 hallucination-guard 使用 |
| `error_categories` | object[] | 選填 | 錯誤分類定義，供 error-recovery 使用 |
| `batch_strategy` | object | 選填 | 批次驗證策略，供 hallucination-guard 使用 |
| `atoms_dir` | string | 選填 | 原子知識目錄路徑（預設 `atoms/`） |
| `workflows_dir` | string | 選填 | 工作流程目錄路徑（預設 `workflows/`） |

## 四種執行模式

### STANDALONE — 獨立執行
```json
{
  "execution": {
    "mode": "STANDALONE",
    "priority": 10
  }
}
```
任務只匹配一個延伸模組時使用。多個匹配時選 priority 最小者。

### PIPELINE — 管線串接
```json
{
  "execution": {
    "mode": "PIPELINE",
    "depends_on": ["module-a", "module-b"]
  }
}
```
前一個延伸模組的輸出作為下一個的輸入。按 depends_on 拓撲排序。

### PARALLEL — 平行執行
```json
{
  "execution": {
    "mode": "PARALLEL"
  }
}
```
所有匹配的延伸模組同時執行，結果合併。適用於獨立的分析任務。

### CONDITIONAL — 條件式
```json
{
  "execution": {
    "mode": "CONDITIONAL"
  },
  "keywords": {
    "triggers": ["分析"],
    "file_patterns": ["*.py", "*.js"]
  }
}
```
僅當輸入檔案匹配 file_patterns 時才啟用。

## AI 標準載入流程（7 步）

```
LOAD_1: Read extension.json → 解析 JSON
LOAD_2: 驗證必填欄位存在（name, version, description, keywords.triggers, execution.mode）
LOAD_3: 解析 execution.mode → 決定執行策略
LOAD_4: 若有 classifier.tags → 註冊到 artifact-classifier
LOAD_5: 若有 detector.patterns → 註冊到 pattern-detector
LOAD_6: 若有 risk_rules → 註冊到 hallucination-guard
LOAD_7: 掃描 workflows/ 目錄 → 建立可用工作流程清單
```

## 延伸模組隔離規則

1. 每個延伸模組只能讀寫自己目錄下的檔案
2. 延伸模組之間透過 PIPELINE 傳遞資料，不直接互訪
3. 核心演算法（core/）不可被延伸模組修改
4. workspace/ 為共享區域，但需加延伸模組前綴

## 熱插拔協議

```
新增: 將延伸模組目錄放入 extensions/ → 下次 STEP 1 自動發現
更新: 覆蓋延伸模組目錄 → 下次載入即用新版
移除: 刪除延伸模組目錄 → 自動從路由表消失
```
無需任何註冊指令或重啟動作。

## 快速開始 — 最小 extension.json

```json
{
  "name": "my-extension",
  "version": "1.0.0",
  "description": "這是一個示範延伸模組",
  "keywords": {
    "triggers": ["示範", "demo"]
  },
  "execution": {
    "mode": "STANDALONE"
  }
}
```

將此檔案存為 `extensions/my-extension/extension.json`，
並在 `extensions/my-extension/workflows/` 放入至少一個 workflow 檔案即可。
