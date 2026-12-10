婚禮問答系統｜300 人資料分離版

本版本在前一版同步修正的基礎上，將 Firestore 玩家資料從 game_state/current 拆出，每位賓客使用獨立的 players/{uid} 文件。

檔案
- index.html：修正版前端
- questions.json：題庫（請與 index.html 放在同一目錄）
- firestore.rules：新版 Firestore 安全規則（必須部署）
- firebase.json：Firestore Rules 部署設定

資料結構
1. artifacts/{appId}/public/data/game_state/current
   只存遊戲階段、題號、目前題目、倒數、公布答案狀態與 scoresReady。
2. artifacts/{appId}/public/data/players/{uid}
   每位玩家一份文件，存暱稱、答案、作答時間、題號、分數、本題得分及排名。

同步與防錯設計
- Client 作答時會同時讀取遊戲狀態與自己的玩家文件，確認題號仍相同且答案尚未公布。
- Host 公布答案時先關閉作答，再統一結算玩家文件。
- scoresReady 在所有分數批次完成後才設為 true，Client 不會在分數尚未完成時顯示最終結果。
- 分數寫入使用 lastScoredQuestionIdx 防止重試時重複加分。
- 玩家資料以每批最多 400 筆更新，避免單次批次超過 Firestore 寫入限制。
- Host 監聽 players 集合以更新名單與統計；每位 Client 只監聽自己的玩家文件，避免每位賓客都收到其他 299 人的答案更新。
- Host 結算時會把個人排名與總人數寫回各自玩家文件，Client 只需讀取自己的排名。
- Host 登入時會自動將舊版 game_state/current.players 遷移至 players 子集合，並移除舊欄位。

部署步驟
1. 先備份目前網站與 Firestore 資料。
2. 將新版 index.html、questions.json、firebase.json 放到網站部署目錄。
3. 將本包 firestore.rules 部署到原本使用的 Firebase 專案（firebase.json 指向此規則檔）。
4. 部署新版網站。
5. Host 重新登入一次，讓程式自動遷移舊版玩家資料（若舊資料存在）。
6. 所有賓客手機都重新整理並重新進入 Client 頁面。不要讓舊版頁面繼續作答，因為新版安全規則已改成玩家文件寫入。
7. 確認 Host 大廳能看到所有賓客，再開始測試。

重要注意
- 必須部署新版 firestore.rules；只換 HTML 不足以完成資料分離。
- 新舊版不能混用。部署完成後，Host 與所有 Client 都必須載入新版。
- 舊資料遷移由 Host 登入時執行；請先備份 Firestore。
- 玩家暱稱的重複檢查仍是前端輔助，極端同時加入時可能出現相同暱稱，但不會影響 UID、答案或分數資料。
- 本版本已做 JavaScript 語法與 JSON 格式檢查，但未連接使用者實際 Firebase 專案，也未執行 300 台裝置的真實壓力測試。正式婚禮前必須先用測試 Firebase 專案做多人測試。

建議測試
- 先用 5 台，再用 30 台，最後用 100 台以上逐步測試。
- 300 人同時進入大廳，確認 Host 人數與名單完整。
- 300 人盡可能同時送出答案，確認每人只記錄一次。
- Host 公布答案，確認答案統計、正確答案、分數及排行榜一致。
- 在 Host 公布答案的同時，讓少數 Client 嘗試送出答案，確認已公布後不會接受晚到答案。
- Host 公布答案後立刻切下一題，確認上一題答案不會被帶到下一題。
- 模擬 Host 網路中斷或重新整理，確認 scoresReady=false 時可按「重試分數結算」完成結算。
