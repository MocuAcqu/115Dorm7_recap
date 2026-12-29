# 學七舍 115-1 宿委會回顧

國立臺灣師範大學學七舍宿委會 115 學年度上學期的回顧網站。為手機直式畫面設計，選擇名字後往下滑，就能看到這學期的時間軸、活動照片、住民留言與各項數字，最後寫下對下學期的期許。

## 畫面截圖

| 開場 | 專屬問候 | 學期時間軸 | 年度計劃書成果 |
|:---:|:---:|:---:|:---:|
| <img src="screenshots/opening.webp" width="200" alt="開場頁截圖"> | <img src="screenshots/greeting.webp" width="200" alt="專屬問候頁截圖"> | <img src="screenshots/timeline.webp" width="200" alt="學期時間軸頁截圖"> | <img src="screenshots/achievements.webp" width="200" alt="年度計劃書成果頁截圖"> |

| 住民留言 | 下學期想玩什麼 | 做了多少事 | LINE 群組 |
|:---:|:---:|:---:|:---:|
| <img src="screenshots/comments.webp" width="200" alt="住民留言頁截圖"> | <img src="screenshots/wishes.webp" width="200" alt="下學期想玩什麼頁截圖"> | <img src="screenshots/numbers.webp" width="200" alt="做了多少事頁截圖"> | <img src="screenshots/line-group.webp" width="200" alt="LINE 群組頁截圖"> |

## 特色

- 純 HTML、CSS、JavaScript，不需要安裝套件或編譯
- 文字、數字與名單集中在 `data.js`，改內容不必動到版面程式
- 圖片接近畫面時才載入，載入前先顯示模糊預覽
- 期許寫入 Google Sheet，不需要資料庫

## 頁面順序

| 頁 | 內容 |
|---|---|
| 1 | 開場與選擇名字 |
| 2 | 專屬問候 |
| 3 | 學期時間軸 |
| 4 | 年度計劃書成果 |
| 5 | 四大活動照片牆 |
| 6 | 住民留言與滿意度 |
| 7 | 下學期想玩什麼 |
| 8 | 做了多少事 |
| 9 | 社群與影音 |
| 10 | LINE 群組 |
| 11 | 新夥伴任務 |
| 12 | 宿委個人照 |
| 13 | 宿委們的真心話 |
| 14 | 給整個宿委會的信 |
| 15 | 下學期的期許（必填） |
| 16 | 期許牆 |
| 17 | 下學期見 |
| 18 | 我的回顧卡 |

第 15 頁送出後，才會開放第 16 到 18 頁。如果連續兩次送出失敗，網站會先放行，把內容留在該裝置，下次打開期許牆時再補送。

## 檔案結構

```text
.
├── index.html    頁面結構、樣式與互動
├── data.js       所有文字、數字、名單與試算表網址
├── previews.js   圖片載入前的模糊預覽
├── img/          原尺寸圖片
├── thumb/        縮圖，檔名與 img/ 對應（信箱圖片沒有縮圖）
└── screenshots/  README 使用的畫面截圖
```

## 修改內容

用文字編輯器打開 `data.js`，修改對應的欄位：

| 欄位 | 用途 |
|---|---|
| `sheetUrl` | Google Apps Script 的部署網址 |
| `people` | 名字選單，依序為本名、職位、代稱 |
| `days` | 運作的起訖日，月份從 0 開始，7 代表 8 月 |
| `timeline` | 時間軸 |
| `results` | 年度計劃書成果 |
| `events` | 四大活動與照片 |
| `comments`、`satisfaction` | 住民留言與滿意度 |
| `wishes` | 下學期想要的活動 |
| `work`、`social`、`line` | 各頁的統計數字 |
| `tasks` | 新夥伴任務與時數 |
| `faces` | 宿委個人照 |
| `voices` | 真心話 |
| `letters` | 給宿委會的信 |

數字填 `null` 時，畫面會顯示「待補」。

更換照片時，請用相同檔名的 WebP 檔，同時換掉 `img/` 和 `thumb/` 裡的圖片。`previews.js` 存的是舊照片的模糊預覽，沒有更新時，載入瞬間會先看到舊照片的模糊影像。

## 連接 Google Sheet

期許透過 Google Apps Script 存進試算表的「期許」分頁，欄位為時間、名字、期許。

1. 建立一份 Google Sheet，點「擴充功能」中的「Apps Script」，貼上後端程式。後端程式不在這個 repository 裡，由宿委會另外保存。
2. 執行一次 `setup`，並允許權限。
3. 部署為「網頁應用程式」，執行身分選「我」，存取權選「任何人」。
4. 將 `/exec` 結尾的網址填入 `data.js` 的 `sheetUrl`。

名單有異動時，`data.js` 的 `people` 和後端程式的 `NAMES` 都要改，否則新名字的期許會存不進去。更新後端程式請用「管理部署作業」建立新版本，網址才會維持不變。

期許牆上每個人只顯示最新的一則，試算表會保留所有送出紀錄。

## 在電腦上預覽

直接用瀏覽器打開 `index.html`，或在資料夾內執行：

```bash
python3 -m http.server 8000
```

再打開 `http://localhost:8000`。

在電腦上預覽時送出的期許，也會寫進正式的試算表。只想測試畫面時，請先把 `sheetUrl` 改成空字串 `""`，網站就會進入預覽模式。

## 部署到 GitHub Pages

1. 將所有檔案放在 repository 的最上層。
2. 到「Settings」的「Pages」，Branch 選擇 `main` 並儲存。
3. 等待幾分鐘，頁面上方會出現網站網址。

## 隱私說明

- 網站與 repository 都是公開的。照片、姓名與引用的文字，放上來之前請先取得本人同意。
- 選單沒有密碼，任何人都能選擇任何名字。
- 送出的期許會連同姓名顯示在期許牆，知道網址的人都看得到。
- 請勿將住宿生的姓名、學號、電話、房號或聊天紀錄原始檔放進 repository。
- 網站已加入 `noindex` 設定，請搜尋引擎不要收錄，但這不等於限制存取。

## 使用的字體

- [Noto Serif TC](https://fonts.google.com/noto/specimen/Noto+Serif+TC)：標題與數字
- [Chiron GoRound TC](https://fonts.google.com/specimen/Chiron+GoRound+TC)：內文

字體由 Google Fonts 載入，需要網路連線。

## 製作

國立臺灣師範大學 學七舍宿委會 115 學年度

照片、LOGO 與文字內容的權利屬於學七舍宿委會與原作者，未經同意請勿轉載或另作他用。
