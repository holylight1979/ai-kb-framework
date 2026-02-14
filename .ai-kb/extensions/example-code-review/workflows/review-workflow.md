# 工作流程: 程式碼審查

> 版本: 1.0
> 擴充套件: example-code-review
> 風險等級: 依分類器動態判定

## 狀態流程圖

```
INIT → SCAN → CLASSIFY → REVIEW → REPORT → COMPLETE
  ↓      ↓       ↓         ↓        ↓
  └──────┴───────┴─────────┴────────┴──→ ERROR_RECOVERY
```

## 全域變數

| 變數名稱 | 型別 | 預設值 | 說明 |
|----------|------|--------|------|
| target_file | string | null | 待審查的檔案路徑 |
| file_content | string | null | 檔案內容 |
| file_lines | int | 0 | 檔案行數 |
| tags | list | [] | 分類器偵測到的特徵標籤 |
| risk_level | enum | LOW | 分類器判定的風險等級 |
| findings | list | [] | 審查發現的問題清單 |
| detector_hits | list | [] | 模式偵測器命中的項目 |
| review_depth | enum | QUICK | 審查深度: QUICK / STANDARD / DEEP |

---

## STATE: INIT

> 進入條件: 使用者觸發審查（關鍵詞匹配或手動指定檔案）
> 目的: 驗證目標檔案存在並可讀取

### 動作

1. 接收目標檔案路徑，存入 `target_file`
2. 確認檔案存在且可讀取
3. 讀取檔案完整內容，存入 `file_content`
4. 計算行數，存入 `file_lines`
5. 載入基礎原子:
   - `atoms/review-principles.md`

### 鐵律檢查

- **必須完整讀取目標檔案** — 不得僅憑檔名推斷內容

### 退出條件

- **檔案讀取成功** → 轉換至 `SCAN`
- **檔案不存在或無法讀取** → 轉換至 `ERROR_RECOVERY`（錯誤碼: FILE_NOT_FOUND）

---

## STATE: SCAN

> 進入條件: INIT 成功完成，檔案內容已載入
> 目的: 執行分類器與偵測器，產生標籤與初步發現

### 動作

1. **執行分類器（Artifact Classifier）**:
   - 掃描檔案內容，偵測特徵並加入 `tags`:
     - 包含函式定義 → 加入 `HAS_FUNCTION`
     - 包含類別定義 → 加入 `HAS_CLASS`
     - 包含 TODO/FIXME → 加入 `HAS_TODO`
     - 包含 try-catch/except → 加入 `HAS_EXCEPTION_HANDLING`
     - 包含檔案/網路 I/O → 加入 `HAS_IO`

2. **執行模式偵測器（Detector）**:
   - 以 extension.json 中定義的正則表達式掃描:
     - eval() 呼叫
     - 硬編碼機密
     - SQL 注入模式
     - TODO/FIXME 標記
     - 空的例外捕獲
   - 命中項目存入 `detector_hits`

3. **記錄偵測結果**:
   - 每個命中項記錄: 行號、匹配內容、嚴重程度、提示訊息

### 退出條件

- **掃描完成** → 轉換至 `CLASSIFY`
- **掃描逾時（檔案過大）** → 轉換至 `ERROR_RECOVERY`（錯誤碼: SCAN_TIMEOUT）

---

## STATE: CLASSIFY

> 進入條件: SCAN 完成，tags 與 detector_hits 已產生
> 目的: 依據標籤與指標判定風險等級，決定審查深度

### 動作

1. **判定風險等級**:
   - 依 extension.json 的 `risk_rules` 由上而下評估
   - 取最高匹配等級存入 `risk_level`

2. **決定審查深度**:
   | risk_level | review_depth | 說明 |
   |-----------|-------------|------|
   | LOW | QUICK | 僅檢查偵測器命中項與高優先規則 |
   | MEDIUM | STANDARD | 套用所有原子的完整規則 |
   | HIGH | DEEP | 逐行分析，載入所有原子 |
   | CRITICAL | DEEP | 逐行分析，每項發現個別驗證 |

3. **依標籤決定載入的原子**:
   - `HAS_FUNCTION` 或 `HAS_CLASS` → 載入 `atoms/naming-conventions.md`
   - `HAS_TODO` → 標記待確認項目
   - `HAS_IO` → 重點檢查資源管理
   - `HAS_EXCEPTION_HANDLING` → 檢查錯誤處理完整性

4. **將偵測器命中項分類至 findings**:
   - 依 error_categories（STYLE / LOGIC / SECURITY）歸類

### 退出條件

- **分類完成** → 轉換至 `REVIEW`

---

## STATE: REVIEW

> 進入條件: CLASSIFY 完成，審查深度與載入原子已決定
> 目的: 依據原子中定義的規則逐項審查

### 動作

1. **套用 review-principles.md**:
   - 檢查每個函式是否符合 SRP
   - 檢查所有 I/O 操作的錯誤處理
   - 確認無硬編碼機密

2. **套用 common-bugs.md**（若 review_depth >= STANDARD）:
   - 檢查空值引用
   - 檢查資源洩漏
   - 檢查注入漏洞
   - 檢查迴圈邊界

3. **套用 naming-conventions.md**（若 tags 含 HAS_FUNCTION 或 HAS_CLASS）:
   - 檢查命名風格一致性
   - 標記不符慣例的命名

4. **逐行深度分析**（僅當 review_depth == DEEP）:
   - 逐行檢查邏輯正確性
   - 標記複雜度過高的區段
   - 檢查邊界條件與錯誤路徑

5. **彙整所有發現**:
   - 每項 finding 包含: 檔名、行號、分類、嚴重程度、說明、建議

### 退出條件

- **審查完成** → 轉換至 `REPORT`
- **審查中發現無法判斷的問題** → 寫入 `workspace/staging/` 待人工判斷，繼續審查

---

## STATE: REPORT

> 進入條件: REVIEW 完成，findings 已彙整
> 目的: 產生結構化審查報告

### 動作

1. **依嚴重程度排序 findings**:
   - CRITICAL → ERROR → WARNING → INFO

2. **產生摘要統計**:
   - 各嚴重程度的數量
   - 各分類（STYLE / LOGIC / SECURITY）的數量
   - 風險等級與審查深度

3. **產生報告**:
   ```
   ## 審查報告: {target_file}

   風險等級: {risk_level} | 審查深度: {review_depth}

   ### 摘要
   - CRITICAL: {count} | ERROR: {count} | WARNING: {count} | INFO: {count}

   ### 發現清單
   [依嚴重程度排序的詳細發現]

   ### 建議
   [整體改善建議]
   ```

4. **參照嚴重程度定義**:
   - 引用 `reference/severity-levels.md` 確保分級正確

### 退出條件

- **報告產生完成** → 轉換至 `COMPLETE`

---

## STATE: COMPLETE

> 進入條件: REPORT 已成功產生
> 目的: 輸出報告、更新知識庫

### 動作

1. 輸出審查報告給使用者
2. 若有 CRITICAL 或 ERROR 等級的發現:
   - 提示使用者優先處理
3. 記錄審查統計至 `workspace/logs/`
4. 若審查過程中發現新模式:
   - 建議新增至 `atoms/` 或 `detector.patterns`

### 退出條件

- 工作流程結束

---

## STATE: ERROR_RECOVERY

> 進入條件: 任何狀態發生錯誤
> 目的: 處理審查過程中的異常

### 動作

1. 記錄錯誤至 `workspace/staging/errors/`

2. 依據錯誤碼處理:

| 錯誤碼 | 恢復策略 | 重試上限 |
|--------|---------|---------|
| FILE_NOT_FOUND | 提示使用者確認檔案路徑 | 0 |
| SCAN_TIMEOUT | 分段掃描（每段 500 行） | 2 |
| REVIEW_INCOMPLETE | 輸出已完成部分的報告 | 0 |

3. 若無法恢復:
   - 輸出已收集的部分結果
   - 標記工作流程為「部分完成」
   - 說明失敗原因與建議

### 退出條件

- **恢復成功** → 轉換回原狀態
- **無法恢復** → 輸出部分報告後結束

---

## 原子引用清單

| 原子路徑 | 使用階段 | 用途 |
|----------|---------|------|
| atoms/review-principles.md | INIT, REVIEW | 核心審查原則與 SRP 檢查 |
| atoms/common-bugs.md | REVIEW | 常見錯誤模式檢查 |
| atoms/naming-conventions.md | REVIEW | 命名慣例檢查 |

## 參考資料引用

| 資料路徑 | 使用階段 | 用途 |
|----------|---------|------|
| reference/severity-levels.md | CLASSIFY, REPORT | 嚴重程度等級定義與範例 |
