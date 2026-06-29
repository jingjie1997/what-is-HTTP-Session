# HTTP Session 機制筆記

## 什麼是 Session？

HTTP 是**無狀態協議（stateless）**，每個請求之間互不認識。Session 就是為了解決這個問題——讓伺服器「記住」你是誰。

> **一句話總結：Session 是伺服器幫你記住狀態的機制，瀏覽器只拿一張「號碼牌」（session ID），真正的資料鎖在伺服器裡。**

---

## Session 的運作流程

```
第一次登入：
瀏覽器                          伺服器
  │── POST /login ─────────────▶│
  │                              │ 驗證帳號密碼
  │                              │ 建立 session，存入資料庫
  │                              │ { user_id: 42, role: "admin" }
  │◀── Set-Cookie: sessionid=abc123 ──│

之後每次請求：
  │── GET /dashboard ───────────▶│
  │   Cookie: sessionid=abc123   │ 用 abc123 查資料庫
  │                              │ 找到 → 知道你是 user 42
  │◀── 回傳你的個人頁面 ──────────│
```

### 詳細步驟

1. 伺服器建立 session，產生一個唯一的 session ID（例如 `abc123`）
2. 把 session ID 透過 `Set-Cookie` 傳給瀏覽器
3. 瀏覽器之後每次請求都自動帶上這個 ID
4. 伺服器查資料庫，確認 session ID 存在且未過期
5. 確認身分後，回傳瀏覽器請求的業務資料

> **重要：Session 內容從來不會傳給瀏覽器，瀏覽器只拿到 session ID。**

---

## Session vs Cookie 的差別

| | Cookie | Session |
|---|---|---|
| 存在哪 | **客戶端**（瀏覽器） | **伺服器端** |
| 安全性 | 低（可被看到） | 高（資料在伺服器） |
| 容量 | 4KB 限制 | 幾乎無限 |
| 關係 | 存放 session ID | 真正的資料 |

Cookie 只是拿來**傳遞 session ID** 的工具，真正的資料在伺服器。

---

## 為什麼需要 Session？

### 沒有 Session 的世界

```
瀏覽器：我要看我的訂單
伺服器：你是誰？
瀏覽器：我要看我的訂單
伺服器：你是誰？
（每次都要重新登入）
```

### 有 Session 的世界

```
第一次：登入一次，拿到 session ID
之後每次：帶著 ID 來，伺服器認得你
```

### 具體好處

- **安全性** — 不用每次請求都傳帳號密碼，密碼曝光風險降低
- **狀態保存** — 購物車、登入狀態、語言設定都能記住
- **權限控制** — 確認你是誰之後，才決定你能看什麼、做什麼
- **可以主動踢人** — 伺服器直接刪除 session，該用戶立刻登出

---

## Session 的生命週期

```
登入 → 建立 session → 每次請求帶著 session ID
                                    ↓
                       Session 驗證流程：
                       session ID 存在？→ 沒過期？→ 有權限？→ 回傳資料
                                                        ↓
                                                   過期 → 請重新登入
```

---

## 各語言/框架的 Session 用法

Session 是通用的後端概念，幾乎所有語言都支援，名稱也都叫 Session：

| 語言/框架 | Session 用法 |
|---|---|
| PHP | `$_SESSION['user'] = 42` |
| Node.js (Express) | `req.session.user = 42` |
| Python (Django) | `request.session['user'] = 42` |
| Ruby on Rails | `session[:user_id] = 42` |
| Java (Spring) | `session.setAttribute("user", 42)` |
| Go (Gin) | 透過套件操作 session |

---

## Django 的 Session 設定

### 常見 Session 後端

| 後端 | 說明 |
|------|------|
| `db`（預設） | Session 存在資料庫，客戶端只拿到 session key |
| `cache` | 存在 cache（Redis/Memcached） |
| `file` | 存在伺服器檔案 |
| `signed_cookies` | 整個 session 資料放在 Cookie，並用 HMAC 簽名 |

### `signed_cookies` — Django 的加密 Session

```python
# settings.py
SESSION_ENGINE = 'django.contrib.sessions.backends.signed_cookies'
SECRET_KEY = 'your-very-secret-key'
```

**運作原理：**

```
Session 資料 (JSON)
       ↓
  Base64 編碼
       ↓
  HMAC-SHA256 簽名（用 SECRET_KEY）
       ↓
存入 Cookie: sessionid=eyJ....<signature>
```

> 注意：資料**不是真正加密**（可被 Base64 解碼看到內容），但有**防篡改保護**（修改內容會讓簽名失效）。

### 安全設定建議

```python
# settings.py
SESSION_COOKIE_SECURE = True      # 只允許 HTTPS
SESSION_COOKIE_HTTPONLY = True    # 防 XSS 讀取
SESSION_COOKIE_SAMESITE = 'Lax'  # 防 CSRF
SESSION_EXPIRE_AT_BROWSER_CLOSE = True
SESSION_COOKIE_AGE = 60 * 60 * 24  # 1 天（秒數）
```

---

## 重點整理

| 概念 | 說明 |
|---|---|
| Session | 伺服器用來記住使用者狀態的機制 |
| Session ID | 伺服器發給瀏覽器的唯一識別號碼 |
| Cookie | 瀏覽器存放 session ID 的地方 |
| Session 內容 | 永遠存在伺服器，不會傳給瀏覽器 |
| 加密 Session | 將 session 內容加密後放進 Cookie（`signed_cookies`） |
