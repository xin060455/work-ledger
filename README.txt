我的工作記帳本（iPhone PWA）

這是一個可加入 iPhone 主畫面的網頁 App。要安裝到主畫面，網站必須先部署到 HTTPS 網址。

免費部署建議：GitHub Pages
1. 到 https://github.com 建立免費帳號並登入。
2. 建立一個新的 Public repository，例如 work-ledger。
3. 將這個 ZIP 解壓縮，把 index.html、manifest.json、sw.js、icon.svg、README.txt 上傳到 repository 根目錄。
4. 在 repository 的 Settings > Pages，選擇 Deploy from a branch。
5. Branch 選 main，資料夾選 /(root)，按 Save。
6. 等待 GitHub Pages 顯示網站網址，網址通常是 https://你的帳號.github.io/work-ledger/
7. 用 iPhone 的 Safari 開啟該網址。
8. 點 Safari 的分享按鈕（方框向上箭頭）> 加入主畫面 > 加入。
9. 從 iPhone 桌面點「工作記帳本」圖示開啟。

重要：
- 紀錄存在該 iPhone 的瀏覽器本機儲存空間，不會自動同步到其他裝置。
- 清除 Safari 網站資料可能刪除紀錄；請定期到「統計」匯出 JSON 備份。
- 不要把此網站當成雲端備份；請自行保管匯出的備份檔。
- 本版本是可操作的第一版，收入支出可新增與刪除；上班紀錄可新增與刪除。
