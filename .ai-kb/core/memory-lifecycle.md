# 記憶生命週期管理

> 管理知識庫中所有記憶的建立、分類、提升與清理。
> 任務完成時執行 REFINE 流程。

## 四種記憶類型

| 類型 | 目錄 | 生命週期 | 說明 |
|------|------|---------|------|
| PERMANENT | atoms/ | 永久 | 經驗證的知識原子，隨延伸模組存在 |
| SESSION | workspace/session/ | 單次任務 | 當前任務的暫存資料與日誌 |
| STAGING | workspace/staging/ | 待處理 | 未解決的問題，等待人工或 REFINE |
| REPORT | workspace/reports/ | 保留最新 5 份 | 任務完成報告 |

## 寫入規則與命名慣例

```
PERMANENT:  extensions/{ext}/atoms/{topic}.md    — 只有 REFINE 能寫入
SESSION:    workspace/session/{task_id}_{type}.md — type: log|fixes|metrics|notes
STAGING:    workspace/staging/{timestamp}_{cat}.md — error-recovery 3 輪未解時寫入
REPORT:     workspace/reports/{task_id}_report.md — 每次任務完成時產生
命名格式:   {task_id} = YYYYMMDD-HHMMSS
```

## REFINE 流程

```
REFINE(extension):
  staging_files = SCAN("workspace/staging/*.md")
  IF staging_files IS EMPTY: RETURN

  FOR file IN staging_files:
    content = READ(file)
    evaluation = EVALUATE_FOR_PROMOTION(content)

    SWITCH evaluation.decision:
      CASE "PROMOTE":
        atom_path = DETERMINE_ATOM_PATH(content, extension)
        IF FILE_EXISTS(atom_path): MERGE_INTO_ATOM(content, atom_path)
        ELSE: CREATE_ATOM(content, atom_path)
        DELETE(file)
      CASE "DEFER":
        UPDATE_TIMESTAMP(file)
      CASE "DISCARD":
        DELETE(file)

  LOG_REFINE_RESULTS(results)
```

## 提升評估標準

```
EVALUATE_FOR_PROMOTION(content):
  # 相同類別出現 >= 3 次 → 值得提升
  IF COUNT_SIMILAR(content.category) >= 3:
    RETURN { decision: "PROMOTE", reason: "重複出現的模式" }
  # 標記為已解決 → 提升
  IF content.status == "RESOLVED":
    RETURN { decision: "PROMOTE", reason: "已驗證的解決方案" }
  # 超過 7 天未處理 → 丟棄
  IF AGE(content) > 7_DAYS:
    RETURN { decision: "DISCARD", reason: "過期未處理" }
  RETURN { decision: "DEFER", reason: "等待更多資料" }
```

## Session 清理與報告

```
CLEANUP_SESSION(task_id):
  session_files = SCAN("workspace/session/{task_id}_*.md")
  report = GENERATE_REPORT(session_files)
  WRITE("workspace/reports/{task_id}_report.md", report)
  FOR file IN session_files: DELETE(file)

CLEANUP_REPORTS():
  reports = SORT(SCAN("workspace/reports/*_report.md"), key=timestamp, desc=true)
  IF reports.length > 5:
    FOR old IN reports[5:]: DELETE(old)
```

## 報告格式

```
GENERATE_REPORT(session_files):
  RETURN """
  # 任務報告 {task_id}
  - 時間: {start_time} → {end_time}
  - 延伸模組: {extension_names}
  - 處理工件數: {artifact_count}
  - 風險分佈: {risk_distribution}
  - 修復次數: {fix_count}
  - 偵測問題: {issue_count}
  - 效率指標: 見 efficiency-monitor 輸出
  """
```
