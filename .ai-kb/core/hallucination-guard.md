# 反幻覺防護

> 三條鐵律 + 風險分類器 + 比例驗證。
> 本演算法貫穿整個執行流程，每個修改動作前後皆須呼叫。

## 三條鐵律（固定，延伸模組不可覆寫）

```
鐵律 1 — 來源法則
  產出輸出前必須已 Read 過輸入來源。禁止從記憶或推斷直接產出。
  違規 → 立即中止。

鐵律 2 — 比例法則
  驗證深度由風險分類器決定。不可跳過也不可過度驗證。
  違規 → 重新執行風險分類。

鐵律 3 — 回退法則
  error-recovery 3 輪未解 → 寫入 workspace/staging/ → 停止。
  違規 → 強制寫入 staging 並終止。
```

## 風險分類器

```
CLASSIFY_RISK(action, artifact, extension):
  # 優先使用延伸模組定義的規則
  IF extension.risk_rules IS NOT EMPTY:
    FOR rule IN extension.risk_rules:
      IF MATCH(action, artifact, rule.conditions): RETURN rule.level

  # 通用預設規則
  IF action.type == "DELETE":   RETURN "CRITICAL"
  IF action.type == "MODIFY" AND artifact.is_config: RETURN "HIGH"
  IF action.type == "MODIFY":   RETURN "MEDIUM"
  IF action.type IN ["CREATE", "READ"]: RETURN "LOW"
  RETURN "MEDIUM"  # 不確定時偏向謹慎
```

## 四級驗證深度

| 風險等級 | 驗證行為 | 說明 |
|---------|---------|------|
| LOW | 語法檢查 | 確認輸出格式正確 |
| MEDIUM | 語法 + 語意抽查 | 隨機驗證 20% 的轉換 |
| HIGH | 逐項比對 | 每個修改點與來源逐一比對 |
| CRITICAL | 逐項比對 + 還原測試 | 比對後額外驗證可還原性 |

```
VERIFY(action, risk_level):
  SWITCH risk_level:
    CASE "LOW":     RETURN CHECK_SYNTAX(action.output)
    CASE "MEDIUM":  RETURN CHECK_SYNTAX(action.output)
                    AND VERIFY_SAMPLE(RANDOM_SAMPLE(action.changes, 0.2), action.source)
    CASE "HIGH":    RETURN ALL(VERIFY_CHANGE(c, action.source) FOR c IN action.changes)
    CASE "CRITICAL": RETURN VERIFY(action, "HIGH") AND TEST_REVERSIBILITY(action)
```

## INFERRED 內容升級規則

```
IF content NOT IN source AND content IS inferred:
  UPGRADE risk_level BY 1 (最高到 CRITICAL)
  LOG("INFERRED 內容偵測: {content.summary}, 推斷依據: {inference.reason}")
```

## 批次驗證策略

```
BATCH_VERIFY(actions, extension):
  strategy = extension.batch_strategy ?? {
    critical_verify: "ALL",       high_verify: "ALL",
    medium_verify: "SAMPLE_30",   low_verify: "SAMPLE_10"
  }
  groups = GROUP_BY(actions, key=risk_level)
  FOR level IN ["CRITICAL", "HIGH", "MEDIUM", "LOW"]:
    mode = strategy[level + "_verify"]
    FOR action IN groups[level]:
      IF mode == "ALL": VERIFY(action, level)
      ELIF mode.startswith("SAMPLE_"):
        IF RANDOM() < PARSE_INT(mode.split("_")[1]) / 100:
          VERIFY(action, level)
```

## 驗證失敗處理

```
ON_VERIFY_FAIL(action, failure):
  LOG_FAILURE(failure)
  IF failure.is_recoverable:
    INVOKE("core/error-recovery.md", failure)
  ELSE:
    WRITE("workspace/staging/", failure.details)
    STOP("不可恢復的驗證失敗: {failure.summary}")
```

延伸模組可透過 risk_rules 增加自訂規則，但不可降低鐵律的約束力。
