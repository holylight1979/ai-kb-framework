# 常見錯誤模式

> 來源: 通用軟體工程缺陷分類
> 信心度: VERIFIED
> 前置知識: [atoms/review-principles.md]
> 相關原子: [atoms/naming-conventions.md]
> 觸發條件: 當審查流程進入 REVIEW 狀態且需檢查邏輯錯誤時載入

## 知識

### 1. 空值引用（Null / None Reference）

未檢查可能為空的回傳值，直接存取其屬性或方法。

```python
# 錯誤 — user 可能為 None
user = find_user(user_id)
print(user.name)

# 正確 — 先檢查空值
user = find_user(user_id)
if user is None:
    raise ValueError(f"找不到使用者: {user_id}")
print(user.name)
```
— 來源: 常見執行期錯誤

**審查要點**: 所有回傳可能為空值的函式呼叫後，是否有空值檢查？

### 2. 資源洩漏（Resource Leak）

開啟的檔案、資料庫連線、網路 socket 未正確關閉。

```python
# 錯誤 — 若處理過程拋出例外，檔案不會被關閉
f = open("data.txt")
data = f.read()
process(data)
f.close()

# 正確 — 使用上下文管理器確保資源釋放
with open("data.txt") as f:
    data = f.read()
    process(data)
```
— 來源: 資源管理最佳實踐

**審查要點**: 是否所有可消耗資源皆使用 try-finally 或上下文管理器？

### 3. SQL 注入 / 命令注入

將使用者輸入直接拼接進查詢語句或系統命令。

```python
# 錯誤 — SQL 注入漏洞
cursor.execute(f"SELECT * FROM users WHERE name = '{username}'")

# 正確 — 參數化查詢
cursor.execute("SELECT * FROM users WHERE name = ?", (username,))
```

```javascript
// 錯誤 — 命令注入漏洞
exec(`ls ${userInput}`);

// 正確 — 使用白名單驗證或專用 API
if (allowedPaths.includes(userInput)) {
    fs.readdirSync(userInput);
}
```
— 來源: OWASP Top 10

**審查要點**: 是否有任何外部輸入未經清理就進入查詢或命令？

### 4. 差一錯誤（Off-by-One Error）

迴圈邊界、陣列索引、字串切片的起止值偏差一位。

```javascript
// 錯誤 — 陣列越界（索引從 0 開始，最後有效索引為 length-1）
for (let i = 0; i <= arr.length; i++) {
    console.log(arr[i]);  // i == arr.length 時為 undefined
}

// 正確
for (let i = 0; i < arr.length; i++) {
    console.log(arr[i]);
}
```
— 來源: 常見邏輯錯誤

**審查要點**: 迴圈條件使用 `<` 還是 `<=`？起始索引是否正確？

### 5. 競爭條件（Race Condition）

多個執行緒或非同步操作同時存取共享資源，未加適當同步。

```python
# 錯誤 — 檢查後操作之間可能被其他執行緒介入
if not os.path.exists(filepath):
    with open(filepath, 'w') as f:  # 另一個執行緒可能已建立同名檔案
        f.write(data)

# 正確 — 使用原子操作或鎖
import fcntl
with open(filepath, 'x') as f:  # 'x' 模式: 若已存在則拋出例外
    f.write(data)
```
— 來源: 並行程式設計原則

**審查要點**: 是否有「先檢查再操作」模式？共享狀態是否有同步機制？

### 6. 硬編碼魔術數字

程式碼中直接使用數字常量而無說明，降低可讀性與可維護性。

```go
// 錯誤
if retryCount > 3 {
    return errors.New("failed")
}
time.Sleep(5 * time.Second)

// 正確
const maxRetries = 3
const retryDelay = 5 * time.Second

if retryCount > maxRetries {
    return fmt.Errorf("超過最大重試次數 (%d)", maxRetries)
}
time.Sleep(retryDelay)
```
— 來源: Clean Code 原則

**審查要點**: 是否有未命名的數字或字串常量？其含義是否需要讀者猜測？

## 行動

1. 搜尋目標檔案中所有可能為空的回傳值引用
2. 檢查所有資源開啟操作是否有對應的關閉邏輯
3. 掃描所有字串拼接是否涉及外部輸入
4. 檢查所有迴圈的邊界條件
5. 標記所有硬編碼的魔術數字

## 驗證

- [ ] 零空值引用風險（所有可空值皆已檢查）
- [ ] 零資源洩漏（所有資源皆使用安全釋放模式）
- [ ] 零注入漏洞（所有外部輸入皆已參數化）
- [ ] 迴圈邊界皆已確認正確
- [ ] 無未命名的魔術數字

## 失敗時

→ 載入 [atoms/review-principles.md]（若需重新確認審查標準）
→ 載入 [reference/severity-levels.md]（若需確認問題嚴重程度分類）
→ 寫入 workspace/staging/（若發現新的錯誤模式）
