# 效率監控器

> 度量任務效率 → 與基準比較 → 未達標時自我調校。
> 定期評估（每次任務完成後）。

## 核心指標

| 指標 | 符號 | 說明 | 計算方式 |
|------|------|------|---------|
| 總耗時 | T_total | 任務總時間 | end_time - start_time |
| 學習耗時 | T_learn | 讀取原子與知識的時間 | SUM(atom_read_times) |
| 建置次數 | N_build | 建置/驗證次數 | COUNT(build_invocations) |
| 錯誤次數 | N_error | error-recovery 觸發次數 | COUNT(recovery_invocations) |
| 陷阱次數 | N_trap | hallucination-guard 攔截次數 | COUNT(guard_blocks) |
| Token 消耗 | N_token | 估計 token 總消耗 | SUM(input + output tokens) |

## 效率比率

```
CALCULATE_RATIOS(metrics):
  RETURN {
    learn_ratio: metrics.T_learn / metrics.T_total,                      # 目標 < 20%
    error_rate: metrics.N_error / MAX(metrics.N_build, 1),               # 目標 < 15%
    trap_rate: metrics.N_trap / MAX(metrics.total_operations, 1),        # 目標 < 5%
    first_pass_rate: metrics.first_pass_count / MAX(metrics.total_ops, 1) # 目標 > 85%
  }
```

## 基準比較

```
COMPARE_BASELINE(current_metrics, extension):
  baseline = extension.baseline ?? READ("workspace/baseline.json") ?? {
    learn_ratio: 0.20, error_rate: 0.15, trap_rate: 0.05, first_pass_rate: 0.85
  }
  current = CALCULATE_RATIOS(current_metrics)
  deviations = {}

  FOR name IN baseline.keys():
    IF name IN ["learn_ratio", "error_rate", "trap_rate"]:  # 越低越好
      IF current[name] > baseline[name]:
        deviations[name] = { current: current[name], baseline: baseline[name] }
    ELSE:  # 越高越好
      IF current[name] < baseline[name]:
        deviations[name] = { current: current[name], baseline: baseline[name] }

  RETURN { passed: len(deviations) == 0, deviations: deviations }
```

## 自我調校

```
SELF_OPTIMIZE(comparison):
  IF comparison.passed: RETURN

  FOR metric, dev IN comparison.deviations:
    SWITCH metric:
      CASE "learn_ratio":
        SUGGEST("CONSOLIDATE_ATOMS — 合併相關原子或建立摘要索引")
      CASE "error_rate":
        SUGGEST("ENRICH_PATTERNS — 分析錯誤日誌，新增 detector.patterns")
      CASE "trap_rate":
        SUGGEST("IMPROVE_SOURCE_COVERAGE — 確保操作前已讀取所有來源")
      CASE "first_pass_rate":
        SUGGEST("UPGRADE_SKILLS — 觸發 skill-orchestrator EVOLVE")
```

## 分階段推廣 (A → B → C → D)

```
PHASED_ROLLOUT(optimization):
  # A: 單一工件測試
  IF NOT APPLY_TO_SAMPLE(optimization, size=1).improved: DISCARD; RETURN
  # B: 小批次 (10%)
  IF NOT APPLY_TO_SAMPLE(optimization, ratio=0.1).improved: ROLLBACK; RETURN
  # C: 半數 (50%)
  IF NOT APPLY_TO_SAMPLE(optimization, ratio=0.5).improved: ROLLBACK; RETURN
  # D: 全面推廣
  APPLY_TO_ALL(optimization)
  UPDATE_BASELINE(optimization.affected_metrics)
```

## 效率報告

```
FORMAT_EFFICIENCY_REPORT(metrics, comparison):
  RETURN """
  ## 效率報告
  | 指標 | 數值 | 基準 | 狀態 |
  |------|------|------|------|
  | 學習比率 | {learn_ratio:.0%} | {baseline.learn_ratio:.0%} | {status} |
  | 錯誤率 | {error_rate:.0%} | {baseline.error_rate:.0%} | {status} |
  | 陷阱率 | {trap_rate:.0%} | {baseline.trap_rate:.0%} | {status} |
  | 首次成功率 | {first_pass_rate:.0%} | {baseline.first_pass_rate:.0%} | {status} |
  | 建置次數 | {N_build} | — | — |
  | Token 消耗 | {N_token} | — | — |
  """
```
