---
name: {skill-name}
description: {description}
user-invocable: true
allowed-tools: Bash, Read, Grep, Edit, Write
---

# {name}

> 來源: 手動建立
> 版本: 1.0
> 測試狀態: UNTESTED

## 觸發條件
{trigger conditions — 描述何種使用者指令或上下文會啟動此 Skill}

## 前置條件
- {precondition 1 — 執行前必須滿足的狀態}
- {precondition 2}

## 動作步驟
1. **讀取輸入**: {描述需要讀取的來源檔案或資料}
2. **分析內容**: {描述如何分析輸入內容}
3. **執行轉換**: {描述核心轉換/動作邏輯}
4. **寫入產出**: {描述輸出檔案或結果的寫入方式}
5. **驗證結果**: {描述如何確認動作成功}

## 產出規格
- 輸出位置: {output path or destination}
- 輸出格式: {format description}
- 成功標準: {what constitutes success}

## 錯誤處理
- 若步驟 {N} 失敗: {recovery action}
- 最大重試次數: 3
- 失敗時: 寫入 `workspace/staging/` 並停止

## 自我修正記錄
（初始為空）
