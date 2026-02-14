# 工件分類器

> 讀取延伸模組的 classifier.tags → 掃描輸入工件 → 標記特徵 → 載入對應原子。
> 本演算法在 INDEX.md STEP 6 呼叫，用於決定需要載入哪些知識原子。

## 分類演算法

```
CLASSIFY(artifact, extension):

  tags_def = extension.classifier.tags
  IF tags_def IS EMPTY:
    RETURN { tags: ["generic"], risk: "LOW", atoms: [] }

  features = EXTRACT_FEATURES(artifact)
  matched_tags = []

  FOR tag_rule IN tags_def:
    FOR condition IN tag_rule.conditions:
      IF EVALUATE(condition, features):
        matched_tags.APPEND({
          tag: tag_rule.name,
          confidence: CALCULATE_CONFIDENCE(condition, features),
          atoms: tag_rule.atoms ?? []
        })

  risk = CLASSIFY_RISK(matched_tags, extension.risk_rules)
  atoms_to_load = DEDUPLICATE(FLATTEN(tag.atoms FOR tag IN matched_tags))

  RETURN { tags: matched_tags, risk: risk, atoms: atoms_to_load }
```

## 特徵擷取

```
EXTRACT_FEATURES(artifact):
  RETURN {
    file_extension: artifact.path.extension,
    file_size: artifact.size,
    line_count: COUNT_LINES(artifact),
    content_hash: HASH(artifact.content),     # 需已 Read — 來源法則
    language: DETECT_LANGUAGE(artifact.content),
    has_functions: DETECT_FUNCTIONS(artifact.content),
    has_classes: DETECT_CLASSES(artifact.content),
    has_config: DETECT_CONFIG_PATTERNS(artifact.content)
  }
```

## 風險分類

```
CLASSIFY_RISK(tags, risk_rules):
  IF risk_rules IS EMPTY: RETURN "LOW"
  max_risk = "LOW"
  risk_order = { "LOW": 0, "MEDIUM": 1, "HIGH": 2, "CRITICAL": 3 }
  FOR rule IN risk_rules:
    IF ANY(tag.name IN rule.when_tags FOR tag IN tags):
      IF risk_order[rule.level] > risk_order[max_risk]:
        max_risk = rule.level
  RETURN max_risk
```

## 批次分組

```
BATCH_CLASSIFY(artifacts, extension):
  classified = [CLASSIFY(a, extension) FOR a IN artifacts]
  groups = GROUP_BY(classified, key=risk)
  RETURN {
    groups: groups,
    order: ["CRITICAL", "HIGH", "MEDIUM", "LOW"],
    total: len(artifacts),
    risk_distribution: { level: len(items) FOR level, items IN groups }
  }
```

## classifier.tags 格式範例

```json
{
  "classifier": {
    "tags": [
      {
        "name": "config-file",
        "conditions": [
          { "feature": "file_extension", "operator": "in", "value": [".json", ".yaml", ".toml"] }
        ],
        "atoms": ["config-patterns.md"]
      },
      {
        "name": "source-code",
        "conditions": [
          { "feature": "has_functions", "operator": "eq", "value": true }
        ],
        "atoms": ["code-conventions.md", "api-patterns.md"]
      }
    ]
  }
}
```

## 分類結果快取

同一任務期間，相同 content_hash 的工件不重複分類。
快取鍵：`{extension.name}:{content_hash}`。
