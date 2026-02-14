# 命名慣例

> 來源: 通用程式語言命名慣例
> 信心度: VERIFIED
> 前置知識: []
> 相關原子: [atoms/review-principles.md]
> 觸發條件: 當分類器標記 HAS_FUNCTION 或 HAS_CLASS 時載入

## 知識

### 變數命名

依語言慣例選擇風格，同一專案內必須一致：

| 語言 | 風格 | 範例 |
|------|------|------|
| Python, Go | snake_case | `user_count`, `max_retry` |
| JavaScript, TypeScript, Java, C# | camelCase | `userCount`, `maxRetry` |

— 來源: 各語言官方風格指南

**規則**: 變數名應為名詞或名詞片語，長度與作用域成正比。
- 迴圈計數器: `i`, `j` 可接受
- 區域變數: 2-3 個單字，如 `retry_count`
- 全域/模組變數: 完整描述，如 `max_connection_pool_size`

### 函式命名

函式名應為「動詞 + 名詞」模式，清楚表達動作：

```python
# 良好 — 動詞+名詞，意圖清晰
def calculate_total(items):
def validate_email(address):
def fetch_user_by_id(user_id):

# 不良 — 模糊或缺乏動詞
def process(data):      # 太模糊
def user(id):           # 缺少動詞
def do_stuff(x):        # 無意義
```
— 來源: Clean Code 命名原則

**布林回傳函式**: 使用 `is_`, `has_`, `can_`, `should_` 前綴：
```python
def is_valid(email): ...
def has_permission(user, action): ...
def can_retry(attempt_count): ...
```

### 類別命名

類別名使用 PascalCase（大駝峰），應為名詞或名詞片語：

```java
// 良好
class UserRepository { }
class HttpConnectionManager { }
class OrderValidator { }

// 不良
class DoValidation { }    // 動詞開頭，像函式
class data { }            // 未使用 PascalCase
class Mgr { }             // 過度縮寫
```
— 來源: 通用 OOP 命名慣例

### 常數命名

常數使用 UPPER_SNAKE_CASE，清楚標示其不可變性：

```python
MAX_RETRY_COUNT = 3
DEFAULT_TIMEOUT_SECONDS = 30
API_BASE_URL = "https://api.example.com"
```
— 來源: 通用慣例

**例外**: 部分語言（如 Go）的匯出常數使用 PascalCase，應遵循語言慣例。

### 一致性優先原則

當專案已有既定風格時，**遵循現有風格優先於個人偏好**。
混合風格比「錯誤」風格造成更多混亂。
— 來源: 實務經驗

## 行動

1. 掃描目標檔案，識別所有變數、函式、類別、常數的命名
2. 判斷檔案使用的命名風格（snake_case / camelCase / PascalCase）
3. 檢查是否有混合風格的情況
4. 標記不符合慣例的命名

## 驗證

- [ ] 同一檔案內命名風格一致
- [ ] 函式名皆為動詞+名詞模式
- [ ] 類別名皆為 PascalCase 名詞
- [ ] 常數皆為 UPPER_SNAKE_CASE
- [ ] 布林函式使用 is_/has_/can_ 前綴

## 失敗時

→ 載入 [atoms/review-principles.md]（若需判斷命名問題的嚴重程度）
→ 寫入 workspace/staging/（若發現專案特有的命名規則需記錄）
