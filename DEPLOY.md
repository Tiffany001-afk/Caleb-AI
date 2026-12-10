# GitHub Pages 上架教學
1. 登入 https://github.com/ ，點右上角 + → New repository。
2. Repository name 填 Caleb-AI，選 Public，建立空儲存庫。
3. 解壓縮發布 ZIP。在儲存庫選 uploading an existing file（或 Add file → Upload files），上傳解壓後的內容，不要上傳 ZIP 或外層資料夾。確認 index.html 位於根目錄，data/story_memory.json 位於 data 資料夾。若隱藏檔未上傳，可用 Add file → Create new file 建立 .nojekyll（可留空）及 .gitignore（複製本包內容）。
4. Commit changes 至 main。
5. Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main → /(root) → Save。
6. 等候部署完成，在 Settings → Pages 查看 Visit site。網址通常是 https://你的帳號.github.io/Caleb-AI/ 。若失敗，查看 Actions 的部署紀錄。
7. 使用無痕視窗測試離線聊天、故事搜尋、動畫及記憶。語音辨識可能需要網路及麥克風權限。

更新：上傳新版 index.html 覆蓋原檔並提交。故事 JSON 可單獨更新，但使用者仍須在設定中手動匯入新版 JSON；匯入會合併或覆蓋相符項目。先匯出自訂資料。不同網址或裝置的本機記憶不會自動搬移。

公開前確認素材及故事摘要的發布權利。切勿提交金鑰、私人聊天紀錄或個人記憶。
