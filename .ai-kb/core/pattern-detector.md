# 模式偵測器

> 讀取延伸模組的 detector.patterns → 掃描輸出結果 → 匹配問題模式 → 回報。
> 本演算法在 workflow 執行完成後呼叫，用於品質把關。

## 偵測演算法

```
DETECT(output, extension):
  patterns_def = extension.detector.patterns
  IF patterns_def IS EMPTY:
    RETURN { issues: [], summary: "無已定義的偵測模式" }

  issues = []
  FOR pattern IN patterns_def:
    FOR match IN SCAN(output, pattern.regex):
      issues.APPEND({
        pattern_id: pattern.id, severity: pattern.severity,
        location: match.location, matched_text: match.text,
        message: INTERPOLATE(pattern.message, match),
        fix_type: pattern.fix_type,       # "auto" | "manual" | "suggest"
        fix_action: pattern.fix_action ?? null
      })

  issues = SORT(issues, key=SEVERITY_ORDER[severity], descending=true)
  RETURN {
    issues: issues,
    summary: FORMAT_SUMMARY(issues),
    has_blockers: ANY(i.severity == "BLOCKER" FOR i IN issues),
    auto_fixable: [i FOR i IN issues WHERE i.fix_type == "auto"]
  }
```

## 嚴重度等級

| 等級 | 代碼 | 說明 | 處理方式 |
|------|------|------|---------|
| 阻斷 | BLOCKER | 必須修復才能繼續 | 立即進入 error-recovery |
| 錯誤 | ERROR | 功能性問題 | 嘗試自動修復 |
| 警告 | WARNING | 潛在問題 | 記錄並建議修復 |
| 提示 | INFO | 風格或最佳實踐 | 僅記錄 |

## 問題處理

```
HANDLE_ISSUES(result):
  IF result.has_blockers:
    INVOKE("core/error-recovery.md", result.issues)
    RETURN

  FOR issue IN result.auto_fixable:
    ok = EXECUTE_FIX(issue.fix_action, issue.location)
    IF NOT ok: issue.fix_type = "manual"  # 降級為手動

  manual = result.issues.WHERE(fix_type == "manual")
  IF manual.length > 0: REPORT_TO_USER(manual)

  suggestions = result.issues.WHERE(fix_type == "suggest")
  IF suggestions.length > 0: LOG_SUGGESTIONS(suggestions)
```

## detector.patterns 格式範例

```json
{
  "detector": {
    "patterns": [
      {
        "id": "unused-import",
        "regex": "^import .+ // unused$",
        "severity": "WARNING",
        "message": "未使用的匯入: {matched_text}",
        "fix_type": "auto",
        "fix_action": "DELETE_LINE"
      },
      {
        "id": "hardcoded-secret",
        "regex": "(password|secret|api_key)\\s*=\\s*[\"'].+[\"']",
        "severity": "BLOCKER",
        "message": "偵測到硬編碼機密: {location}",
        "fix_type": "manual"
      },
      {
        "id": "todo-comment",
        "regex": "//\\s*TODO",
        "severity": "INFO",
        "message": "TODO 註解: {matched_text}",
        "fix_type": "suggest"
      }
    ]
  }
}
```

## 偵測範圍

偵測器僅掃描當前任務的輸出，不掃描未修改的既有內容。
若延伸模組需要全量掃描，應在 workflow 中明確指定。
