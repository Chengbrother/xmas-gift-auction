# 2026 浪流連聖誕交換禮物

聖誕節交換禮物的籌碼競標小遊戲。主持人開房間，大家用自己的手機暗標；也可以一支手機傳著玩。

線上版：https://chengbrother.github.io/xmas-gift-auction/

## 檔案說明

| 檔案 | 說明 |
| --- | --- |
| `index.html` | 整個遊戲（單一檔案，含樣式與程式） |
| `logo.jpg` | 標誌圖片 |
| `database.rules.json` | Firebase Realtime Database 的安全規則草稿 |

## 玩法概要

1. **主持人**開啟網頁，建立房間，會取得一組 4 位數房號。
2. **玩家**用手機輸入房號和名字加入；每人拍一張禮物照片，並寫一句話描述。
3. 遊戲開始後，每人用手機**暗標**，用籌碼競標禮物。
4. 也可以選擇「一支手機傳著玩」的本機模式，不需要網路。

## 技術架構

- 純前端：HTML / CSS / JavaScript 寫在 `index.html` 裡，沒有建置步驟。
- 多人同步使用 **Firebase Realtime Database**。
- 字型使用 Google Fonts（Noto Sans TC）。

資料結構（都在 `rooms/{房號}` 底下）：

- `state`：主持人發布的遊戲狀態（JSON 字串）
- `players/{玩家ID}`：玩家名稱、是否在線
- `bids/{玩家ID}`：暗標出價
- `ops/{玩家ID}`：玩家操作紀錄
- `photos/{玩家ID}`：禮物照片（縮成 400px 的 JPEG）與描述
- `tch/{玩家ID}`：挑戰／交換相關的選擇
- `gp`：禮物照片的備份

## 自行架設

如果你想自己開一個專案來玩（不使用原本的 Firebase 專案）：

1. 到 [Firebase Console](https://console.firebase.google.com/) 建立新專案。
2. 新增 **Web App**，複製 `firebaseConfig`。
3. 開啟 **Realtime Database**（建立資料庫時選擇所在區域）。
4. 把 `index.html` 裡的 `FB_CONFIG` 換成你的設定（搜尋 `FB_CONFIG`）。
5. 到資料庫的 **Rules** 分頁，貼上 `database.rules.json` 的內容並發布。
6. 把 repo 推到 GitHub，在 **Settings → Pages** 選擇 `main` 分支根目錄，即可取得網址。

## 安全注意事項

- Firebase 的 `apiKey` 放在前端是正常的；真正的保護來自 **資料庫安全規則**。
- 本專案目前**沒有登入機制**，任何知道房號的人都能讀寫該房間。規則草稿只限制資料格式、大小與路徑，並禁止列出所有房間。
- 房號只有 4 位數字，屬於弱保護，適合朋友之間小規模使用，不適合敏感資料。
- 玩家名稱、出價和照片都會存進資料庫。遊戲結束後，如果不想保留，可以到 Firebase Console 手動刪除 `rooms` 底下的資料。
- 若要更安全，可以改用 Firebase **Anonymous Auth**，讓規則綁定 `auth.uid`，這需要修改程式碼。
- **規則草稿尚未在 Firebase 實機測試**，請先用 Rules Playground 測試，再用兩支手機實際玩一輪確認沒有寫入被拒。

## 授權

（請作者自行補上，例如 MIT 或「僅供朋友間使用」。）
