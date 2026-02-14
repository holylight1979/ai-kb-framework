# Skill 登錄表 (Registry)

> 所有已註冊 Skill 的清單

## 現有 Skill 清單

| 名稱 | 位置 | 用途 | 狀態 |
|------|------|------|------|
| _(系統初始化時為空)_ | | | |

## 自動建立的 Skill

當 skill-orchestrator 偵測到重複操作模式（≥3 次）時，會自動：
1. 建立 Skill 於 `.claude/skills/{name}/SKILL.md`
2. 在此登錄表新增條目
3. 測試通過後標記為 TESTED

## Skill 與 Workflow 整合

```
任何延伸模組的 workflow:
  COMPLETE → skill-orchestrator#DETECT → 檢查操作簽名
  → 若偵測到重複模式 → 自動建立新 Skill
```
