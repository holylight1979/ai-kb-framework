# 錯誤恢復迴圈

> 最多 3 輪：分類錯誤 → 載入相關原子 → 修復 → 重新驗證。
> 3 輪未解 → 寫入 staging → 停止（鐵律 3）。

## 恢復演算法

```
RECOVER(error, extension, round=1):
  IF round > 3:
    WRITE_STAGING(error)
    LOG("錯誤恢復失敗，已寫入 staging: {error.summary}")
    RETURN ABORT

  category = CLASSIFY_ERROR(error, extension)
  atoms = LOAD_REPAIR_ATOMS(category, extension)
  fix = GENERATE_FIX(error, category, atoms)
  result = APPLY_FIX(fix)
  verification = INVOKE("core/hallucination-guard.md", result)

  IF verification.passed:
    LOG_FIX(error, fix, round)
    RETURN SUCCESS
  ELSE:
    RETURN RECOVER(verification.new_error, extension, round + 1)
```

## 錯誤分類

```
CLASSIFY_ERROR(error, extension):
  # 優先使用延伸模組定義的分類
  IF extension.error_categories IS NOT EMPTY:
    FOR cat IN extension.error_categories:
      IF MATCH(error, cat.conditions):
        RETURN { category: cat.name, repair_atoms: cat.repair_atoms,
                 strategy: cat.strategy }

  # 通用分類
  IF error.type == "SYNTAX":            RETURN { category: "語法錯誤", strategy: "retry" }
  IF error.type == "SEMANTIC":          RETURN { category: "語意錯誤", strategy: "transform" }
  IF error.type == "MISSING_SOURCE":    RETURN { category: "來源缺失", strategy: "escalate" }
  IF error.type == "VERIFICATION_FAIL": RETURN { category: "驗證失敗", strategy: "retry" }
  RETURN { category: "未知錯誤", strategy: "escalate" }
```

## 修復策略

| 策略 | 說明 | 行為 |
|------|------|------|
| retry | 重試相同操作 | 重新執行，可能調整參數 |
| transform | 轉換方法 | 使用替代方案處理 |
| skip | 跳過此項 | 標記為已跳過，繼續下一項 |
| escalate | 升級處理 | 立即寫入 staging，通知使用者 |

```
GENERATE_FIX(error, category, atoms):
  SWITCH category.strategy:
    CASE "retry":     RETURN { action: "REDO", params: ADJUST_PARAMS(error) }
    CASE "transform": RETURN { action: "TRANSFORM", alternative: FIND_ALTERNATIVE(error, atoms) }
    CASE "skip":      RETURN { action: "SKIP", reason: error.summary }
    CASE "escalate":  RETURN { action: "ESCALATE", details: error }
```

## Staging 寫入格式

```
WRITE_STAGING(error):
  path = "workspace/staging/{timestamp}_{error.category}.md"
  content = """
  # 未解決錯誤
  - 時間: {timestamp}
  - 分類: {error.category}
  - 嘗試輪次: {round}
  - 錯誤摘要: {error.summary}
  - 最後嘗試的修復: {last_fix.description}
  - 原始錯誤詳情: {error.full_details}
  """
  WRITE(path, content)
```

## 修復日誌

每次成功修復都記錄到 session 日誌，供 skill-orchestrator 分析：

```
LOG_FIX(error, fix, round):
  APPEND("workspace/session/{task_id}_fixes.md", """
  ## 修復 #{fix_counter}
  - 錯誤: {error.summary}
  - 分類: {error.category}
  - 策略: {fix.action}
  - 輪次: {round}/3
  - 結果: 成功
  """)
```
