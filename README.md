# 后庄國小公開備觀議課一覽

網址：https://chunyulai0225.github.io/houzhuang-open-class/

老師填寫 Google 表單後，試算表裡的 Apps Script 會自動整理資料並上傳到這裡，網頁約 1～5 分鐘後更新。

## 檔案說明

| 檔案 | 用途 |
|---|---|
| index.html | 網頁本身，每年都不用改 |
| years.json | 學年度清單，由程式自動維護 |
| data-115.json、data-116.json… | 各學年度的公開課資料，由程式自動產生 |

## 每學年開學時要做的事（約 10 分鐘）

1. **複製表單**：在 Google 表單把前一年的表單「建立副本」，改名為新學年度。題目文字不要改，程式靠題目名稱辨識欄位。
2. **貼上程式**：打開新表單的回覆試算表 →「擴充功能 → Apps Script」→ 貼上 Code.gs（可從前一年的 Apps Script 複製）→ 把最上方的 `SCHOOL_YEAR` 改成新學年度，例如 `'117'` → 儲存。
3. **更新 GitHub 權杖**（權杖最長一年，建議每年換新）：
   - GitHub 頭像 → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token
   - Repository access：Only select repositories → 只勾 houzhuang-open-class
   - Permissions：Contents → Read and write
   - 產生後複製 `github_pat_` 開頭的權杖
4. **放入權杖**：Apps Script 左側齒輪「專案設定」→「指令碼屬性」→ 屬性 `GITHUB_TOKEN`，值貼上權杖 → 儲存。
5. **執行設定**：回到編輯器，函式選單選 `setup` → 執行 → 依畫面授權（進階 → 前往 → 允許）。
6. **關閉舊表單**：前一年的表單設為「不接受回覆」，並可刪除前一年 Apps Script 的觸發條件（左側時鐘圖示）。

完成後網站會自動顯示新學年度，右上角可切換查看往年紀錄。

## 平常的維護

- **不用做任何事**，老師重新填寫時會自動採用最新一筆。
- 偶爾看一下試算表的「**管理檢查**」分頁，⚠ 開頭的項目需要確認。
- 需要修正時到「**校正**」分頁加一行：
  - 時間戳記：從「管理檢查」複製
  - 動作：修改／隱藏／保留為另一場
  - 要修改的欄位、新的內容：動作為「修改」時才要填
- 想立刻更新：試算表上方選單「公開課網頁 → 立即更新網頁」。

## 出問題時

- 「管理檢查」第一行出現「❌ 更新失敗」：最常見是權杖過期，照上面第 3、4 步換新權杖即可。
- 網頁顯示「無法讀取公開課資料」：確認 GitHub 上有 years.json 和當年度的 data-學年度.json。
