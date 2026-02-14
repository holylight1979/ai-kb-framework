# 審查原則

> 來源: 通用軟體工程最佳實踐
> 信心度: VERIFIED
> 前置知識: []
> 相關原子: [atoms/common-bugs.md, atoms/naming-conventions.md]
> 觸發條件: 當啟動程式碼審查工作流程時，作為基礎原子載入

## 知識

### 三大審查軸心

程式碼審查圍繞三個核心維度進行，每次審查皆須涵蓋：

1. **可讀性（Readability）**
   - 他人能否在無額外說明下理解此段程式碼的意圖？
   - 變數與函式命名是否具自我描述性？
   - 註解是否解釋「為什麼」而非「做什麼」？
   — 來源: 通用原則

2. **可維護性（Maintainability）**
   - 修改此段程式碼是否會意外影響其他模組？
   - 是否存在重複邏輯可抽取為共用函式？
   - 相依性是否清晰且最小化？
   — 來源: 通用原則

3. **安全性（Security）**
   - 所有外部輸入是否經過驗證與清理？
   - 機密資訊是否從程式碼中分離？
   - 權限檢查是否在正確的層級執行？
   — 來源: OWASP 指南

### 單一職責原則（SRP）檢查

每個函式應只做一件事。違反 SRP 的徵兆：

```python
# 違反 SRP — 混合了資料取得、處理、輸出
def process_order(order_id):
    data = db.query(f"SELECT * FROM orders WHERE id={order_id}")  # 取得
    total = sum(item.price for item in data.items)                 # 處理
    send_email(data.customer, f"Total: {total}")                   # 輸出
    return total

# 符合 SRP — 各函式職責單一
def fetch_order(order_id):
    return db.query_parameterized("SELECT * FROM orders WHERE id=?", order_id)

def calculate_total(order):
    return sum(item.price for item in order.items)

def notify_customer(customer, total):
    send_email(customer, f"Total: {total}")
```
— 來源: Clean Code 原則

### 錯誤處理完整性檢查

審查時確認以下項目：

- 每個可能失敗的操作是否都有對應的錯誤處理？
- 錯誤訊息是否包含足夠的除錯資訊？
- 例外處理是否捕獲具體型別而非通用例外？
- 資源（檔案、連線）是否在錯誤發生時正確釋放？
— 來源: 防禦性程式設計原則

## 行動

1. 逐一檢查目標檔案中的每個函式，判斷是否符合 SRP
2. 標記超過 30 行的函式，建議拆分
3. 檢查所有 I/O 操作是否有對應的錯誤處理
4. 確認無裸露的通用例外捕獲（如 `except Exception`）

## 驗證

- [ ] 每個函式的職責可用一句話描述
- [ ] 所有外部呼叫皆有錯誤處理
- [ ] 無硬編碼的機密資訊
- [ ] 註解解釋的是「為什麼」而非「做什麼」

## 失敗時

→ 載入 [atoms/common-bugs.md]（若發現疑似邏輯錯誤）
→ 載入 [atoms/naming-conventions.md]（若命名不一致）
→ 寫入 workspace/staging/（若發現新的反模式類型）
