# 工作流程: [工作流程名稱]

<!--
  工作流程使用狀態機（State Machine）模式定義。
  每個狀態有明確的進入條件、執行動作、退出條件。
  狀態之間透過轉換（Transition）連接。
-->

> 版本: 1.0
> 擴充套件: {所屬擴充套件名稱}
> 風險等級: LOW / MEDIUM / HIGH / CRITICAL

## 狀態流程圖

```
INIT → PROCESS → VERIFY → COMPLETE
  ↓        ↓        ↓
  └──→ ERROR_RECOVERY ←──┘
```

## 全域變數

<!--
  工作流程執行期間共享的變數。
  在 INIT 階段初始化，後續狀態可讀寫。
-->

| 變數名稱 | 型別 | 預設值 | 說明 |
|----------|------|--------|------|
| target_file | string | null | 目標檔案路徑 |
| findings | list | [] | 發現的問題清單 |
| risk_level | enum | LOW | 當前風險等級 |
| retry_count | int | 0 | 錯誤重試次數 |

---

## STATE: INIT

> 進入條件: 工作流程被觸發（由 extension.json 的 triggers 匹配）
> 目的: 初始化環境、驗證輸入、載入必要資源

### 動作

1. 驗證輸入參數完整性
2. 確認目標檔案或資源存在
3. 載入核心原子：
   - `atoms/{基礎原子}.md`
4. 初始化全域變數
5. 呼叫核心演算法（若需要）：
   - 參考 `core/algorithms/{演算法名稱}.md`

### 退出條件

- **成功** → 轉換至 `PROCESS`
- **輸入無效** → 轉換至 `ERROR_RECOVERY`（錯誤碼: INVALID_INPUT）

---

## STATE: PROCESS

> 進入條件: INIT 成功完成
> 目的: 執行核心處理邏輯

### 動作

1. 依據風險等級決定處理深度：
   - LOW: 快速掃描，僅檢查高優先規則
   - MEDIUM: 標準掃描，套用所有常規規則
   - HIGH/CRITICAL: 深度掃描，逐行分析
2. 套用相關原子中定義的規則：
   - 根據分類器標籤載入對應原子
   - 執行每個原子的「行動」區段
3. 記錄所有發現至 `findings` 變數
4. 核心演算法參考：
   - `core/algorithms/{相關演算法}.md`（如需進階處理）

### 退出條件

- **處理完成** → 轉換至 `VERIFY`
- **處理逾時** → 轉換至 `ERROR_RECOVERY`（錯誤碼: TIMEOUT）
- **資源不足** → 轉換至 `ERROR_RECOVERY`（錯誤碼: RESOURCE_LIMIT）

---

## STATE: VERIFY

> 進入條件: PROCESS 成功完成
> 目的: 驗證處理結果的正確性

### 動作

1. 執行 extension.json 中定義的 `verify_commands`
2. 對每個發現項目進行交叉驗證：
   - 確認問題確實存在（非誤報）
   - 分配嚴重程度等級
3. 依據批次策略決定驗證深度：
   - LOW 風險: 批次驗證（每批最多 10 項）
   - MEDIUM 風險: 小批次驗證（每批最多 3 項）
   - HIGH/CRITICAL 風險: 逐項驗證

### 退出條件

- **驗證通過** → 轉換至 `COMPLETE`
- **驗證失敗** → 轉換至 `ERROR_RECOVERY`（錯誤碼: VERIFY_FAILED）

---

## STATE: COMPLETE

> 進入條件: VERIFY 成功通過
> 目的: 產生最終輸出、清理資源

### 動作

1. 整理 `findings` 為結構化報告
2. 輸出結果（依 extension.json 的 `output_type`）：
   - `report`: 產生文字報告
   - `patch`: 產生修改建議
   - `transform`: 直接套用變更
3. 記錄執行統計至 `workspace/logs/`
4. 清理暫存資源

### 退出條件

- 工作流程結束

---

## STATE: ERROR_RECOVERY

> 進入條件: 任何狀態發生錯誤時轉入
> 目的: 嘗試恢復或優雅地失敗

### 動作

1. 記錄錯誤資訊至 `workspace/staging/errors/`
2. 依據錯誤碼執行恢復策略：

| 錯誤碼 | 恢復策略 | 重試上限 |
|--------|---------|---------|
| INVALID_INPUT | 提示使用者修正輸入 | 0 |
| TIMEOUT | 縮小處理範圍後重試 | 2 |
| RESOURCE_LIMIT | 降低處理深度後重試 | 1 |
| VERIFY_FAILED | 回退至 PROCESS 重新處理 | 1 |

3. 若重試次數超過上限：
   - 輸出部分結果（若有）
   - 標記工作流程為「部分完成」
   - 記錄失敗原因供後續分析

### 退出條件

- **恢復成功** → 轉換回原狀態繼續執行
- **無法恢復** → 工作流程結束（標記失敗）

---

## 原子引用清單

<!--
  列出此工作流程會引用的所有原子。
  在各狀態的「動作」中以路徑方式引用。
-->

| 原子路徑 | 使用階段 | 用途 |
|----------|---------|------|
| atoms/{原子一}.md | PROCESS | {用途說明} |
| atoms/{原子二}.md | PROCESS | {用途說明} |
| atoms/{原子三}.md | VERIFY | {用途說明} |

## 核心演算法引用

<!--
  列出此工作流程引用的核心演算法。
  核心演算法定義在 core/algorithms/ 目錄下，
  為跨擴充套件共用的通用處理邏輯。
-->

| 演算法路徑 | 使用階段 | 用途 |
|-----------|---------|------|
| core/algorithms/{演算法}.md | {階段} | {用途說明} |
