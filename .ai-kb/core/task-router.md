# 任務路由器

> 接收使用者指令 → 掃描延伸模組 → 匹配 → 建立執行計畫。
> 本演算法在 INDEX.md STEP 2-3 呼叫。

## 路由演算法

```
ROUTE(user_command):

  # 階段一：掃描與建表
  extensions = SCAN("extensions/*/extension.json")
  route_table = {}
  FOR ext IN extensions:
    FOR trigger IN ext.keywords.triggers:
      route_table[trigger] = {
        name: ext.name, mode: ext.execution.mode,
        priority: ext.execution.priority ?? 100,
        depends_on: ext.execution.depends_on ?? [],
        file_patterns: ext.keywords.file_patterns ?? []
      }

  # 階段二：關鍵詞匹配
  tokens = TOKENIZE(user_command)
  matched = []
  FOR token IN tokens:
    FOR trigger IN route_table.keys():
      IF FUZZY_MATCH(token, trigger, threshold=0.8):
        matched.APPEND(route_table[trigger])

  # 階段三：CONDITIONAL 檔案模式匹配
  IF task_has_input_files:
    FOR ext IN extensions WHERE ext.mode == "CONDITIONAL":
      IF ANY(GLOB_MATCH(file, p) FOR file IN input_files FOR p IN ext.file_patterns):
        matched.APPEND(ext)

  RETURN BUILD_PLAN(DEDUPLICATE(matched, key=name))
```

## 執行計畫建構

```
BUILD_PLAN(matched):
  IF len(matched) == 0:
    RETURN ASK_USER("無匹配的延伸模組，請描述您要執行的任務")
  IF len(matched) == 1:
    RETURN { type: "SINGLE", extension: matched[0] }

  modes = UNIQUE(ext.mode FOR ext IN matched)

  IF modes == {"STANDALONE"}:
    RETURN { type: "SINGLE", extension: MIN(matched, key=priority) }
  IF "PIPELINE" IN modes:
    ordered = TOPOLOGICAL_SORT(matched.WHERE(mode=="PIPELINE"), key=depends_on)
    RETURN { type: "PIPELINE", sequence: ordered }
  IF "PARALLEL" IN modes:
    RETURN { type: "PARALLEL", extensions: matched.WHERE(mode=="PARALLEL") }

  # 混合模式：PIPELINE → PARALLEL → STANDALONE 依序執行
  plan = { type: "MIXED", stages: [] }
  IF has_pipeline: plan.stages.APPEND({ type: "PIPELINE", sequence: ordered })
  IF has_parallel: plan.stages.APPEND({ type: "PARALLEL", extensions: parallel })
  IF has_standalone: plan.stages.APPEND({ type: "SINGLE", extension: best })
  RETURN plan
```

## 模糊匹配規則

```
FUZZY_MATCH(token, trigger, threshold):
  IF token == trigger: RETURN true                          # 完全匹配
  IF trigger IN token OR token IN trigger: RETURN true      # 包含匹配
  similarity = 1 - LEVENSHTEIN(token, trigger) / MAX(len(token), len(trigger))
  RETURN similarity >= threshold                            # 編輯距離
```

## ASK_USER 回退

當以下任一條件成立時觸發：
1. 匹配數為 0（完全未命中）
2. 多個 STANDALONE priority 相同（無法決斷）
3. PIPELINE 依賴存在環（拓撲排序失敗）

回退格式：
```
「目前安裝的延伸模組有：{列出全部名稱與描述}。
 您的指令匹配到 {N} 個：{列出名稱}。請指定或提供更多資訊。」
```

## 路由快取

路由表在單次任務期間不變。跨任務不快取（確保熱插拔生效）。
