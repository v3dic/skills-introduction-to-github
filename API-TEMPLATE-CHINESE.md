# 個人 API 使用模板（中文版）

這份模板不是「死抄例子」，而是你自己的 API 速查表。
見到任何 API 時，只要跟住填一遍，就可以直接變成你自己的工作流程。

---

## 1. API 是做什麼的？

目的：
- 這個 API 幫我做什麼？
- 我想要的結果是什麼？

範例：
- 取得 GitHub 倉庫清單
- 創建新 issue
- 查詢某個 workflow 的狀態

**填寫方式：**
- 不要寫技術細節，先寫目的
- 如果不知道，就寫「我要得到 XXX」


## 2. 這個 API 在哪裡？（Endpoint）

- URL / 端點：
  - 例如：`https://api.github.com/repos/{owner}/{repo}/issues`
- 方法：
  - `GET` / `POST` / `PUT` / `DELETE`

**填寫方式：**
- 找到 API 文檔裡最上面的 endpoint
- 直接複製 URL 和方法


## 3. 需要什麼身份？（Auth / Token）

- 這個 API 需要令牌嗎？
- 需要哪一種令牌？
  - GitHub Token / OpenAI Key / API Key
- 需要放在哪裡？
  - `Authorization` header
  - `Bearer` 令牌

**填寫方式：**
- 如果需要，寫上「需要 token」和「放在 header」
- 如果不需要，就寫「公開 API，不需要 token」


## 4. 我要給它什麼資料？（Request 資料）

### URL 參數
- 例如：`{owner}`, `{repo}`, `{issue_number}`

### 查詢參數（Query）
- 例如：`?state=open&per_page=10`

### 本體資料（Body）
- `POST` 或 `PUT` 時要給的 JSON
- 例如：
  ```json
  {
    "title": "新 issue",
    "body": "這是內容"
  }
  ```

**填寫方式：**
- 在 API 文檔裡找到 `Request` 節
- 只記你實際要用的欄位，不要全都抄


## 5. 我希望得到什麼結果？（Response）

- 這個 API 會回什麼？
- 我最關心的有哪些欄位？
  - 例如：`id`, `html_url`, `state`

**填寫方式：**
- 如果不知道，先寫「我想知道是否成功」
- 如果有範例回應，挑出最重要的幾個欄位


## 6. 是否要付費 / 有沒有次數限制？

- 免費 / quota / 收費？
- 如果付費，怎麼判斷？
- 如果有次數限制，寫上：
  - `Rate limit` / `毎分鐘多少次`
  - `每月額度`

**填寫方式：**
- 看文檔裡的 Pricing 或 Rate Limit
- 如果不清楚，先寫「不確定，需再查」


## 7. 該怎樣測試？（Terminal 命令）

把這部分寫成你可以直接執行的命令。

範例：
```bash
curl -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title":"Hello","body":"測試"}' \
  https://api.github.com/repos/v3dic/skills-introduction-to-github/issues
```

**填寫方式：**
- 看到 API 文檔後，讓我幫你寫成 `curl` 命令
- 之後你直接在終端機執行


## 8. 這個 API 會用在哪裡？（應用場景）

- 我會在什麼情況下用這個 API？
- 這個 API 能幫我完成哪一個工作？

範例：
- 每次新增 issue 時自動寫入「bug 報告」
- 查詢某個 workflow 是否完成

**填寫方式：**
- 只寫一句話：這個 API 的實際用途


## 9. 我是不是已經有範例？（Example）

這裡不是讓你抄範例，而是把你找到的範例整理成自己的版本。

- 範例來源：URL / 文檔位置
- 我修改了那些地方：
  - 只保留我需要的參數
  - 如果有多餘的欄位，就刪掉

**填寫方式：**
- 寫上「從哪裡看到的範例」
- 寫上「我只用到這些欄位」


## 10. 下一步我怎麼用？

- 先把這個表填好
- 再讓助理幫你生成 `curl` 或腳本
- 執行測試
- 確定可以用後，把命令保存到 `api-scripts.sh`
- 下次直接打 `bash api-scripts.sh` 用

---

## 這個模板和例子的差別

- **例子**：給你一段現成的代碼，可能是別人的，不一定對你有用
- **模板**：給你一個你可以填寫的格式，變成你自己的 API 使用說明

例子可以幫你理解，但你不應該直接照抄。
模板是你自己的工具，填一份，就成為你這次 API 的專屬手冊。

---

## 如何用這個模板（最簡單步驟）

1. 找到 API 文檔
2. 填 1 到 5 項
3. 填 7 項，生成執行命令
4. 在終端機執行看看結果
5. 如果成功，保存到 `api-scripts.sh`

---

## 例子：你可以這樣填

### 1. API 目的
查某個 GitHub 倉庫的 issue 清單。

### 2. Endpoint
`GET https://api.github.com/repos/v3dic/skills-introduction-to-github/issues`

### 3. Auth
需要 GitHub Token，放在 `Authorization: token $GITHUB_TOKEN`

### 4. Request 參數
`?state=open&per_page=5`

### 5. Response
我想要 `id`, `title`, `html_url`, `state`

### 6. 是否收費
GitHub API 有 rate limit，但這個不用付費

### 7. 測試命令
```bash
curl -H "Authorization: token $GITHUB_TOKEN" \
  "https://api.github.com/repos/v3dic/skills-introduction-to-github/issues?state=open&per_page=5"
```

### 8. 應用場景
我要查最近 5 個 open issue，看看有哪些要處理。

### 9. 例子來源
GitHub 官方 API docs

### 10. 下一步
把這個命令存到 `api-scripts.sh`，下次直接執行。
