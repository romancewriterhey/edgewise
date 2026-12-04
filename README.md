# 《沿邊緣奔跑 EDGEWISE》合本網站

## 檔案
- `index.html`：整個網站（文字、樣式、程式都在這一個檔案）
- `assets/`：封面與內頁圖片

## 放上 GitHub Pages
1. 把 `index.html` 和 `assets` 資料夾上傳到 repo 根目錄
2. repo 的 Settings → Pages → Source 選 `main` 分支、`/ (root)` → Save
3. 幾分鐘後網站會出現在 `https://帳號.github.io/repo名稱/`

## 修改內容
打開 `index.html`，搜尋以下關鍵字：
- **作品試閱與作者簡介**：搜尋 `const STORIES`。段落開頭加 `@c ` 是置中標楷體，加 `@a ` 是置中小字出處。〈Soundmate〉的試閱補上後，把 `text:null` 換成文字陣列即可。
- **定價、內頁磅數**：搜尋 `？？？元`、`？？磅`，改完順便刪掉旁邊的 `<span class="tbd">待定</span>`
- **匯款資訊、聯繫方式、印刷單位**：搜尋 `待補`
- **手寫標題圖檔**：把圖片命名為 `title-hand.png` 放進 `assets`，搜尋 `title-hand`，把 `沿邊緣奔跑<span class="stroke"></span>` 換成 `<img src="assets/title-hand.png" alt="沿邊緣奔跑">`（頁尾也有一個 `class="hand"` 可以照樣換）
- **顏色**：檔案最上方 `:root` 區塊

## 串接 Google 表單（預購資料會進 Google 試算表）
1. 開一份 Google 表單，依序建立 4 題「簡答」：買方姓名、電子郵件、社群帳號、購買本數。**不要開「收集電子郵件地址」，也不要限制登入**，否則網站送不進去。
2. 表單右上角「⋮」→「取得預先填入的連結」，每題隨便填（例如 aaa、bbb），按「取得連結」→ 複製。
3. 連結長得像：
   `https://docs.google.com/forms/d/e/1FAIpQL.../viewform?usp=pp_url&entry.123456=aaa&entry.234567=bbb...`
   - `entry.123456` 這種編號就是各題的代號，依填的內容對回是哪一題
   - 把 `/viewform` 以前的部分加上 `/formResponse`，就是送出網址
4. 在 `index.html` 搜尋 `const FORM_CONFIG`，填入 `action` 和各欄位的 `entry` 編號。
5. 在「回覆」分頁點「連結至試算表」，資料就會自動進試算表。建議另外加「已付款」「已通知」「已在賣貨便下單」三欄方便核對。

### 測試
- 網址結尾加上 `#test`（例如 `.../index.html#test`）就能在開放日前試填，**這個模式不會送出資料**。
- 要測試真的送出：暫時把 `opens` 改成今天以前的日期，填一筆，確認試算表有出現後改回來，並刪掉測試資料。

### 開放／截止時間
`FORM_CONFIG` 裡的 `opens`、`closes`（台灣時間）。時間外按鈕會自動鎖住，狀態文字也會自動切換。

### 注意
因為 Google 的限制，網站無法得知 Google 那邊是否真的收到，所以送出後的「登記完成」畫面是網站自己顯示的。開放期間請偶爾比對試算表筆數。
