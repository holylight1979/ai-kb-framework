# 技能自成長編排器

> DETECT → CREATE → TEST ⇄ CORRECT(max 3) → DEPLOY → MONITOR → EVOLVE。
> 任務完成後自動偵測可提取的操作模式並建立可複用技能。

## DETECT — 操作簽名偵測

```
DETECT_SKILLS(session_log):
  operations = EXTRACT_OPERATIONS(session_log)
  signatures = {}
  FOR op IN operations:
    sig = COMPUTE_SIGNATURE(op)
    signatures[sig] = signatures.get(sig, 0) + 1

  # 出現 >= 3 次視為技能候選
  candidates = [sig FOR sig, count IN signatures WHERE count >= 3]
  existing = READ("skills/registry.md")
  RETURN [c FOR c IN candidates WHERE c NOT IN existing]
```

## CREATE — 技能建立

```
CREATE_SKILL(candidate):
  skill = {
    id: GENERATE_ID(candidate), name: SUMMARIZE(candidate.operations),
    version: "0.1.0", trigger: EXTRACT_TRIGGER(candidate),
    steps: FORMALIZE_STEPS(candidate.operations),
    test_cases: EXTRACT_TEST_CASES(candidate),
    status: "DRAFT", success_rate: null, usage_count: 0
  }
  WRITE("skills/drafts/{skill.id}.md", FORMAT_SKILL(skill))
  RETURN skill
```

## 技能模板格式

```markdown
# 技能: {name}
- ID: {id} | 版本: {version} | 狀態: DRAFT|TESTING|DEPLOYED|EVOLVED|DEPRECATED
- 觸發條件: {trigger} | 成功率: {success_rate}% | 使用次數: {usage_count}
## 步驟
1. {step_description}
## 測試案例
- 輸入: {test_input} → 預期: {expected_output}
## 變更歷史
- {version}: {change_description}
```

## TEST — 自測驗證

```
TEST_SKILL(skill):
  results = []
  FOR tc IN skill.test_cases:
    actual = EXECUTE_SKILL(skill.steps, tc.input)
    results.APPEND({ passed: COMPARE(actual, tc.expected_output), actual: actual })
  pass_rate = COUNT(r.passed FOR r IN results) / len(results)
  IF pass_rate >= 0.9: RETURN { status: "PASS", pass_rate: pass_rate }
  ELSE: RETURN { status: "FAIL", pass_rate: pass_rate, failures: results.WHERE(NOT passed) }
```

## CORRECT — 自我修正（最多 3 輪）

```
CORRECT_SKILL(skill, test_result, round=1):
  IF round > 3:
    skill.status = "DRAFT"  # 退回草稿，等待人工介入
    RETURN ABORT
  diagnosis = ANALYZE_FAILURES(test_result.failures)
  skill.steps = ADJUST_STEPS(skill.steps, diagnosis)
  new_result = TEST_SKILL(skill)
  IF new_result.status == "PASS": RETURN SUCCESS
  ELSE: RETURN CORRECT_SKILL(skill, new_result, round + 1)
```

## DEPLOY — 註冊部署

```
DEPLOY_SKILL(skill):
  skill.status = "DEPLOYED"
  WRITE("skills/{skill.id}.md", FORMAT_SKILL(skill))
  APPEND("skills/registry.md", "| {skill.id} | {skill.name} | {skill.trigger} | DEPLOYED |")
  DELETE("skills/drafts/{skill.id}.md")
```

## MONITOR — 使用監控

```
MONITOR_SKILL(skill_id):
  skill = READ("skills/{skill_id}.md")
  skill.usage_count += 1
  IF execution_success: skill.success_count += 1
  skill.success_rate = skill.success_count / skill.usage_count * 100
  IF skill.success_rate < 70 AND skill.usage_count >= 5:
    skill.status = "NEEDS_EVOLUTION"
  WRITE("skills/{skill_id}.md", FORMAT_SKILL(skill))
```

## EVOLVE — 進化

```
EVOLVE_SKILL(skill):
  recent_failures = GET_RECENT_FAILURES(skill.id, limit=10)
  skill.version = INCREMENT_VERSION(skill.version)
  skill.steps = IMPROVE_STEPS(skill.steps, recent_failures)
  result = TEST_SKILL(skill)
  IF result.status == "FAIL": CORRECT_SKILL(skill, result)
  skill.status = "EVOLVED"
  DEPLOY_SKILL(skill)
```

## 註冊表格式 (skills/registry.md)

`| ID | 名稱 | 觸發條件 | 狀態 | 成功率 | 使用次數 |`
