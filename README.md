# 弗傳慈心 線上祝福賀卡製作 (FCTSeCards)

財團法人臺中市私立弗傳慈心社會福利慈善事業基金會 × 儲蓄互助社 的單頁式線上祝福賀卡製作工具，免安裝、免登入即可在瀏覽器即時編輯並下載賀卡圖片。

- **線上使用（GitHub Pages）：** https://wcs127.github.io/FCTSeCards/
- **GitHub 專案：** https://github.com/wcs127/FCTSeCards

## 功能特色

- **5 種內建賀卡版型＋自訂上傳：**
  - 🎄 聖誕祝福卡（聖誕樹與雪花）
  - 🏮 2027 新年賀卡（紅金燈籠煙火）
  - 🎈 歡樂正方形（1:1 氣球煙火）
  - 🐷 儲蓄互助社（大豬公與金幣）
  - 🍱 志工送餐拜年（溫暖愛心便當）
  - 📤 支援上傳自訂背景圖片（JPG / PNG / WebP），並可隨時恢復預設版型
- **即時預覽與個人化祝福編輯：**
  - 可自訂收件人稱呼、祝福賀詞、署名／寄件人
  - 內建常用快捷祝福語一鍵套用，支援重新填寫
- **文字樣式與品牌徽章設定：**
  - 文字顏色預設色盤與自訂選色器
  - 文字位置切換（上方／置中／下方）與字級調整（22px–50px）
  - 半透明毛玻璃文字底框開關
  - FCTS 愛心徽章與品牌小字顯示開關
  - 背景節慶粒子特效開關
- **一鍵分享：**
  - 下載高解析賀卡圖片（PNG）
  - 一鍵複製祝福文字，方便貼上至 LINE 或其他通訊軟體

## 檔案結構

```text
FCTSeCards/
├── index.html     # 主程式（HTML + Tailwind CSS CDN + Canvas 繪製邏輯）
├── fctslogo.png   # 弗傳慈心官方愛心 Logo（頁首、favicon 與賀卡徽章）
├── kuaikuai.png   # 快快吉祥物官方圖檔（賀卡主角插圖）
├── README.md      # 專案說明文件
├── LICENSE        # MIT 授權條款
└── .gitignore     # Git 忽略清單
```

## 本機使用方式

本專案為純前端靜態網頁，無須安裝 Node.js 或其他套件：

```bash
git clone https://github.com/wcs127/FCTSeCards.git
cd FCTSeCards
open index.html
```

（亦可透過 GitHub Desktop Clone 後直接雙擊 `index.html` 開啟；樣式與字型使用 Tailwind CSS CDN 與 Google Fonts，建議於有網路的環境開啟以獲得完整顯示效果。）

## 授權與版權

- 程式碼授權：[MIT License](LICENSE) — Copyright (c) 2026 Samuel Wu (wcs127)
- 品牌圖檔與名稱（`fctslogo.png`、`kuaikuai.png`）：© 2026-2027 財團法人臺中市私立弗傳慈心社會福利慈善事業基金會 × 弗傳慈心儲蓄互助社
