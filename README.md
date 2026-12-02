# 存碳養綠 greenLedger_plantGame

> 用「綠色帳本」記下每天消費產生的碳排放，再用省下來的額度和點數養一株虛擬植物。

這是一個大學課程（資訊管理・後端連接）的團隊專題，2022 年 12 月完成。網站以 **JSP + MySQL** 寫成，把「記帳」和「碳足跡（carbon footprint，一個行為造成的溫室氣體排放量，通常換算成公斤二氧化碳）」綁在一起：每記一筆消費，系統就估算這筆消費排了多少碳，並從當天的碳排額度裡扣掉。

---

## 目錄

- [為什麼做這個](#為什麼做這個)
- [功能總覽](#功能總覽)
- [技術架構](#技術架構)
- [專有名詞小抄](#專有名詞小抄)
- [資料夾結構](#資料夾結構)
- [資料庫設計](#資料庫設計)
- [怎麼在自己電腦上跑起來](#怎麼在自己電腦上跑起來)
- [核心規則怎麼算](#核心規則怎麼算)
- [目前的限制與已知問題](#目前的限制與已知問題)
- [團隊](#團隊)

---

## 為什麼做這個

一般人很難感受到「我今天吃了一份牛肉便當、搭了一趟公車」到底排了多少碳。記帳 App 只記錢，不記環境成本。

「存碳養綠」的想法是：

1. **存碳**：記帳的同時順便算碳排，讓人每天看到自己的碳排量落在「低／理想／普通／高」哪一級。
2. **養綠**：加一個植物養成小遊戲，靠每日簽到、環保問答、參加環保活動換點數，讓「減碳」變得有回饋感。

---

## 功能總覽

| 功能 | 使用者看到什麼 | 主要程式 |
|---|---|---|
| 會員註冊／登入／登出 | 首頁右側的登入框與註冊視窗 | [`index.jsp`](green_account-main/page/index.jsp)、[`reg_mem.jsp`](green_account-main/page/reg_mem.jsp)、[`login_mem.jsp`](green_account-main/page/login_mem.jsp)、[`logout_mem.jsp`](green_account-main/page/logout_mem.jsp) |
| 綠色帳本 | 新增一筆消費（日期、類別、細項、金額、店家、單位、網購或到店、品名），系統算出碳足跡；可依日期區間查詢、勾選刪除 | [`account.jsp`](green_account-main/page/account.jsp)、[`addrecord.jsp`](green_account-main/page/addrecord.jsp)、[`delete_record.jsp`](green_account-main/page/delete_record.jsp) |
| 今日碳排指標 | 顯示今天的消費總額、碳排量與「低／理想／普通／高」等級 | [`account.jsp`](green_account-main/page/account.jsp#L157-L184) |
| 碳權轉贈 | 當天還有剩餘碳排額度時，可以把剩下的額度整包送給另一位會員 | [`giveco2.jsp`](green_account-main/page/giveco2.jsp) |
| 植物養成遊戲 | 成長值／枯萎值、每週簽到表、環保小問題（50 題題庫）、道具背包、花卉圖鑑 | [`game.jsp`](green_account-main/page/game.jsp) |
| 點數商店 | 用點數兌換實體小物（筆記本、種子、環保餐具…），有庫存限制 | [`shop.jsp`](green_account-main/page/shop.jsp)、[`buynow.jsp`](green_account-main/page/buynow.jsp) |
| 會員中心 | 查看與修改個人資料、目前點數、兌換紀錄 | [`user.jsp`](green_account-main/page/user.jsp)、[`changeinfo.jsp`](green_account-main/page/changeinfo.jsp) |
| 後台：發放點數 | 管理員查某位會員某天的消費紀錄，並依活動（綠色商店消費、環保活動…）發點數 | [`login_give.jsp`](green_account-main/page/login_give.jsp)、[`login_man.jsp`](green_account-main/page/login_man.jsp)、[`give_points.jsp`](green_account-main/page/give_points.jsp)、[`adduserpoint.jsp`](green_account-main/page/adduserpoint.jsp) |
| 活動資訊／店家地圖／關於我們 | 純靜態頁：社群連結、活動公告、中壢地區合作蔬食店家地圖（Google Maps 內嵌）、意見回饋表單 | [`activity.html`](green_account-main/page/activity.html)、[`map.html`](green_account-main/page/map.html)、[`about.html`](green_account-main/page/about.html) |

---

## 技術架構

```
瀏覽器
  │  （HTML 表單送出、頁面跳轉）
  ▼
Tomcat（跑 JSP 的伺服器）
  │  每個 .jsp 一開頭都 include connectsql.jsp
  │  connectsql.jsp 用 JDBC 連到本機 MySQL
  ▼
MySQL 資料庫 `green`
  └ 一個每天凌晨 1 點跑的排程（event），把所有人的碳排額度重設成 20 kg
```

- **沒有前後端分離**：每個頁面就是一個 `.jsp` 檔，裡面同時有 HTML 和直接查資料庫的 Java 程式碼。
- **沒有建置工具**：repo 裡沒有 `pom.xml`、`build.gradle` 或 `WEB-INF/web.xml`，JSP 由 Tomcat 在第一次被打開時自動編譯。
- **導覽列是 iframe**：每頁底部用 `<iframe src="nav.html">` 嵌入同一份導覽列。
- **`.html` 和 `.jsp` 同名檔案的差別**：`page/` 底下有一批 `.html`（如 `game.html`、`shop.html`、`user.html`）是**切版用的靜態雛形**，數字是寫死的（例如 `game.html` 的成長值固定顯示 `90/100`）；真正接資料庫的是同名 `.jsp`。

---

## 專有名詞小抄

第一次接觸 Java 網站開發的話，先看這張表：

| 名詞 | 中文意思 | 白話比喻 |
|---|---|---|
| **JSP**（JavaServer Pages） | 夾帶 Java 程式碼的網頁 | 一張「填空式」的網頁範本：伺服器先把 `<% %>` 裡的 Java 跑完、把結果填進空格，再把成品 HTML 交給瀏覽器 |
| **Tomcat** | 執行 JSP 的網頁伺服器 | JSP 的「廚房」：瀏覽器點餐（打開網址），Tomcat 照食譜（.jsp）做菜（產生 HTML） |
| **JDBC**（Java Database Connectivity） | Java 連資料庫的標準介面 | Java 和資料庫之間的「電話線」；MySQL Connector/J 是插在這條線上的 MySQL 專用「話機」 |
| **Session** | 伺服器替每位使用者保存的暫存資料 | 進遊樂園蓋的手章：登入後伺服器記住 `mem_account`（會員帳號），之後每頁都靠它認人 |
| **MySQL Event** | MySQL 內建的排程工作 | 資料庫自己的鬧鐘：每天固定時間自動執行一段 SQL |
| **PreparedStatement** | 「先放問號、再填值」的 SQL 寫法 | 填表格而不是手寫整句話：使用者輸入只會被當成「值」，不會被當成指令執行 |
| **SQL Injection**（SQL 注入） | 一種攻擊手法 | 在輸入框裡塞進 SQL 片段，讓伺服器把它當成指令執行；用字串直接拼接 SQL 就會有這個風險 |

---

## 資料夾結構

```
greenLedger_plantGame/
├── README.md
├── sql/
│   └── green.sql              ← 建資料庫、建表、塞初始資料（類別係數、題庫、商品…）
├── account.css                ← account.jsp 實際引用的樣式（路徑 ../../account.css）
├── account.html               ┐
├── activity.html              ├ 與 green_account-main/page/ 底下的同名檔內容完全相同（重複檔）
├── map.html                   ┘
└── green_account-main/        ← 網站本體
    ├── index.html             ← 首頁的靜態雛形
    ├── asset/
    │   ├── css/               ← 各頁樣式
    │   ├── img/               ← 植物、種子、商品、圖示、社群 QR code
    │   └── js/                ← 註冊／修改失敗時的提示
    └── page/
        ├── connectsql.jsp     ← 資料庫連線設定（每個 JSP 都會 include）
        ├── catchDateRan.jsp   ← 產生時間戳字串（買東西、刪紀錄時用）
        ├── index.jsp          ← 首頁＋登入＋註冊
        ├── account.jsp …      ← 綠色帳本
        ├── game.jsp           ← 植物養成
        ├── shop.jsp …         ← 點數商店
        ├── user.jsp …         ← 會員中心
        ├── give_points.jsp …  ← 管理員後台
        ├── nav.html           ← 共用導覽列
        ├── test.jsp、testprint.jsp ← 開發時的測試頁
        └── *.html             ← 靜態雛形頁
```

---

## 資料庫設計

全部定義在 [`sql/green.sql`](sql/green.sql)，共 15 張表、1 個排程：

| 資料表 | 存什麼 | 備註 |
|---|---|---|
| `users` | 後台管理員帳密 | 預設一組 `user` / `1234` |
| `vip` | 會員資料、點數 `vPoint`、當日剩餘碳排額度 `vCO2` | 預設一組 `user` / `1234`（見下方「怎麼跑起來」第 7 步的注意事項） |
| `category` | 消費類別（食衣住行其他）與每個細項的碳排係數 | 例：素食 1.5、非素食 2.4、捷運 0.04（每公里） |
| `store` | 店家類型 | 獨立商店、連鎖商店、綠色商店… |
| `pattern` | 消費型態 | 網路（×0.6）、自購 |
| `trade` | 帳本的每一筆消費紀錄 | 含算出來的碳足跡 `tCO2` |
| `carbon` | 碳權轉贈紀錄 | |
| `item` / `back` | 道具定義（復活液、肥料、澆水）／每位會員持有的道具數量 | |
| `exam` | 環保小問題題庫 | 50 題，`eYes` 是正解 |
| `sign` | 每位會員本週七天的簽到狀態 | |
| `photo` / `vphoto` | 10 種花卉圖鑑／會員已解鎖的花 | |
| `flower` / `vflower` | 植物階段（種子、發芽、花苞、枯萎）／會員目前那株植物的狀態、成長值、枯萎值 | |
| `goods` / `tgoods` | 點數商店商品／兌換紀錄 | `gID = 0` 是「手續費」，刪帳本紀錄扣點時用 |
| `activity` / `vactivity` | 可發點數的活動／發點紀錄 | |

排程 `CO_date`（[`green.sql` 第 37–40 行](sql/green.sql#L37-L40)）：每天凌晨 1 點把**所有會員**的 `vCO2` 設回 20。

---

## 怎麼在自己電腦上跑起來

> ⚠️ repo 沒有附部署設定，以下步驟是**從程式碼反推**出來的，撰寫這份 README 時沒有實際跑過；版本號是依程式用到的套件推估。

### 需要的東西

| 軟體 | 建議版本 | 為什麼 |
|---|---|---|
| MySQL | 8.x | `connectsql.jsp` 的連線字串帶 `serverTimezone=UTC`，這是搭配 Connector/J 8 常見的寫法 |
| Tomcat | **9.x 或更舊** | JSP 裡 `import javax.servlet.*`；Tomcat 10 起改名為 `jakarta.servlet`，舊名稱會編譯失敗 |
| MySQL Connector/J | 5.1 或 8.0 | 程式載入的是 `com.mysql.jdbc.Driver` 這個舊類別名稱 |
| JDK | 8 或以上 | Tomcat 9 的需求 |

### 步驟

1. **建資料庫**：用 MySQL Workbench 或命令列執行 `sql/green.sql`。
   ```bash
   mysql -u root -p < sql/green.sql
   ```
   ⚠️ 這支腳本第一行就是 `DROP database IF EXISTS green;`，**會清掉同名資料庫**。

2. **打開 MySQL 排程器**（否則每天重設碳排額度的 event 不會跑）：
   ```sql
   SET GLOBAL event_scheduler = ON;
   ```

3. **改資料庫帳密**：打開 [`green_account-main/page/connectsql.jsp`](green_account-main/page/connectsql.jsp)，第 10 行寫死的是 `root` / `1234`，改成你自己的。

4. **放 JDBC 驅動**：把 `mysql-connector-j-*.jar` 複製到 Tomcat 的 `lib/` 資料夾。

5. **部署**：把**整個 repo 資料夾**複製到 Tomcat 的 `webapps/` 底下（不要只放 `green_account-main`，因為 `account.jsp` 用 `../../account.css` 引用根目錄的樣式檔）。

6. **啟動 Tomcat**，打開：
   ```
   http://localhost:8080/greenLedger_plantGame/green_account-main/page/index.jsp
   ```

7. **先註冊一個新帳號再玩**。`green.sql` 預設的會員 `user` 只建了 `vip` 這一筆，沒有建 `vflower`、`sign`、`back` 的資料；正常註冊流程（[`reg_mem.jsp` 第 51–66 行](green_account-main/page/reg_mem.jsp#L51-L66)）才會一起建好，否則植物遊戲頁會因為查不到植物資料而出錯（依程式推論，未實測）。

8. **後台**：首頁登入框下方的「後台管理員登入」，預設帳密 `user` / `1234`。

---

## 核心規則怎麼算

### 碳足跡

在 [`addrecord.jsp` 第 76–92 行](green_account-main/page/addrecord.jsp#L76-L92)：

```
係數 = category 表裡該細項的 ctranslate

如果細項是「月水電費」或「月瓦斯費」：
    碳足跡 = 金額 × 係數 × 單位
否則：
    碳足跡 = 係數 × 單位

如果是網購：碳足跡 × 0.6
```

例：記一筆「非素食 × 2 份、到店購買」→ 設計上碳足跡 = 2.4 × 2 = 4.8 kg（實際存進資料庫的是整數，見下方已知問題）。

如果記的是**今天**的帳，這筆碳足跡會從會員的 `vCO2`（當日剩餘額度，每天重設為 20）扣掉。

### 今日碳排等級

[`account.jsp` 第 172–184 行](green_account-main/page/account.jsp#L172-L184)，依今天所有紀錄的碳足跡加總：

| 今日碳排（kg） | 等級 |
|---|---|
| 0 ～ 未滿 7 | 低 |
| 7 ～ 未滿 20 | 理想 |
| 20 ～ 未滿 27 | 普通 |
| 27 以上（或負數） | 高 |

### 點數怎麼來、怎麼用

| 動作 | 點數變化 | 出處 |
|---|---|---|
| 管理員依活動發點 | +50 或 +500（依 `activity` 表） | [`adduserpoint.jsp`](green_account-main/page/adduserpoint.jsp#L25-L68) |
| 刪除一筆帳本紀錄 | −1（記成兌換「手續費」） | [`delete_record.jsp`](green_account-main/page/delete_record.jsp#L56) |
| 兌換商品 | −商品點數，商品庫存 −1 | [`buynow.jsp`](green_account-main/page/buynow.jsp#L36-L54) |

### 植物養成（設計上的玩法）

- **簽到**：每天第一次打開遊戲頁自動簽到，成長值 +10；前一天沒簽到則枯萎值 +10（[`game.jsp` 第 256–286 行](green_account-main/page/game.jsp#L256-L286)）。
- **環保小問題**：從 50 題題庫隨機抽一題，答對可多澆兩次水、答錯一次。
- **圖鑑**：植物開花後解鎖對應的花卉圖鑑，並換一顆新種子。

> 問答與開花目前的實際行為和設計不同，見下一節。

---

## 目前的限制與已知問題

這是課程專題，以「做出可展示的功能」為主。讀程式碼時發現下面這些地方，若要繼續開發或拿來參考，建議先知道：

### 功能面

| 問題 | 出處 | 影響 |
|---|---|---|
| 導覽列的「植物養成」連到靜態雛形 `game.html`，不是接資料庫的 `game.jsp` | [`nav.html` 第 22 行](green_account-main/page/nav.html#L22) | 從選單點進去看到的是寫死的假資料；要手動把網址改成 `game.jsp` |
| 問答的加水邏輯寫在 JSP `<% %>` 裡，但放在 JavaScript 的 `if/else` 之中 | [`game.jsp` 第 392–411 行](green_account-main/page/game.jsp#L392-L411) | JSP 在伺服器端**頁面載入時**就把兩段 SQL 都執行了，與使用者有沒有作答、答對答錯無關；淨效果是每次載入頁面澆水次數 +1 |
| 問答的正確答案永遠是第 (1) 個選項，而且預設已勾選 | [`game.jsp` 第 213 行](green_account-main/page/game.jsp#L213) | 沒有實際判斷對錯 |
| 開花判斷用 `==` 比較字串，且 `flower` 表沒有「開花」這個階段 | [`game.jsp` 第 73 行](green_account-main/page/game.jsp#L73) | 植物不會開花，圖鑑無法解鎖 |
| 開花加點的 SQL 用了 `vip` 表不存在的欄位 `vfAccount` | [`game.jsp` 第 97 行](green_account-main/page/game.jsp#L97) | 若真的走到這段會報錯 |
| 道具只有顯示，沒有使用功能；也沒有澆水按鈕的後端 | `game.jsp` | 成長值只會靠簽到增加 |
| 簽到表沒有每週清空的機制 | `green.sql`、`game.jsp` | 第二週起的簽到狀態會沿用上週 |
| 碳排係數存成文字（如 `'1.5'`），程式用 `getInt` 讀取，碳足跡也存成整數 | [`green.sql` 第 48 行](sql/green.sql#L48)、[`addrecord.jsp` 第 81 行](green_account-main/page/addrecord.jsp#L81) | 小數係數可能被截斷或讀取失敗（依程式推論，未實測） |
| 會員中心的「兌換紀錄」查詢沒有限定會員 | [`user.jsp` 第 139 行](green_account-main/page/user.jsp#L139) | 會看到**所有人**的兌換紀錄 |
| 帳本的「顯示圖表」區塊是空的 | [`account.jsp` 第 239–254 行](green_account-main/page/account.jsp#L239-L254) | 原本想呼叫 Python 畫圖，因權限問題未完成，程式已註解掉 |
| 「關於我們」的意見回饋表單沒有送出目標 | [`about.html`](green_account-main/page/about.html) | 填了不會存到任何地方 |

### 安全面（若要上線一定要先處理）

| 問題 | 出處 |
|---|---|
| 密碼以明文存放在資料庫 | [`green.sql` 第 7–18 行](sql/green.sql#L7-L18) |
| 資料庫用 `root` 帳號、密碼寫死在程式裡 | [`connectsql.jsp` 第 10 行](green_account-main/page/connectsql.jsp#L10) |
| 部分 SQL 用字串拼接使用者輸入，有 SQL Injection 風險 | 例：[`reg_mem.jsp` 第 47 行](green_account-main/page/reg_mem.jsp#L47)、[`addrecord.jsp` 第 94 行](green_account-main/page/addrecord.jsp#L94)、[`account.jsp` 第 335 行](green_account-main/page/account.jsp#L335) |
| 刪除帳本紀錄時，查碳足跡那一步只用 `tID`、沒限定擁有者 | [`delete_record.jsp` 第 59 行](green_account-main/page/delete_record.jsp#L59)（後面真正的 `DELETE` 有帶帳號條件） |
| 流水號用「目前最大值 + 1」產生，兩人同時操作可能撞號 | 例：[`addrecord.jsp` 第 54–71 行](green_account-main/page/addrecord.jsp#L54-L71) |

---

## 團隊

10 位同學跨系組成（資管、國貿、應數、物理、企管），成員介紹見網站「關於我們」頁（[`member.html`](green_account-main/page/member.html)）；程式貢獻者見本 repo 的 [Contributors](https://github.com/ijustwanthighergrade/greenLedger_plantGame/graphs/contributors)。

社群：[Instagram](https://www.instagram.com/greenbook_1228/)・[YouTube](http://www.youtube.com/@greenbook_1228)
