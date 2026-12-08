# 2026 聖誕祝福電子賀卡

聯通整合系統股份有限公司 2026 年聖誕暨新年電子賀卡，給合作夥伴的線上祝福頁面。

賀卡本體只有一個 `index.html` 檔案，不需要建置，也不依賴任何外部資源，用瀏覽器直接打開就能看。

## 畫面流程

1. **封面**：深藍夜空中的金框卡片，顯示「Merry Christmas & Happy New Year」，背景有閃爍的星星、飄落的雪花和流星。
2. **開啟**：點擊封面後，卡片向後翻轉淡出，一棵由粒子組成的星光聖誕樹從底部長出。
3. **祝福文字**：聖誕樹移到左側，右側的祝福語逐字淡入。標題寫完後會轉成會流動的金色光澤。
4. **重新開啟**：文字全部出現後，會顯示「重新開啟賀卡」按鈕，可以回到封面重新播放。

## 使用方式

- **本機預覽**：用瀏覽器（Chrome、Edge、Safari、Firefox）直接開啟 `index.html`。
- **線上網址**：<https://itmckira.github.io/2026itmcxmas/>（GitHub Pages，`main` 分支根目錄，推送後約 1 分鐘自動更新）。

## 分享預覽

把網址貼到 LINE、Facebook、Slack、Teams 等平台時，會顯示賀卡封面圖、標題和說明。這些資訊來自 `index.html` `<head>` 內的 Open Graph（`og:*`）標籤，封面圖是 `og-cover.jpg`（1200×630，約 45KB；WhatsApp 等平台要求 300KB 以下）。

- 修改封面文字後，請重新截圖產生 `og-cover.jpg`（見下方指令），否則預覽圖會是舊的。
- 各平台會快取預覽，已經分享過的網址不一定立即更新。最快的做法是在網址後加上版本參數，例如 `https://itmckira.github.io/2026itmcxmas/?v=2`，平台會當成新網址重新抓取。Facebook 可用 [Sharing Debugger](https://developers.facebook.com/tools/debug/) 重新抓取；LINE 可用 [Page Poker](https://poker.line.naver.jp/) 清除快取。
- 若網址改變（例如改用自訂網域），要一併修改 `og:url` 與 `og:image` 的網址，它們必須是完整的 https 網址。

重新產生封面圖（Git Bash，需安裝 Google Chrome 與 Python Pillow）：

```bash
sed 's|</style>|main{display:none}#scene{height:100svh}</style>|' index.html > og.html
"/c/Program Files/Google/Chrome/Application/chrome.exe" --headless=new --disable-gpu \
  --hide-scrollbars --force-device-scale-factor=1 --window-size=1200,630 \
  --virtual-time-budget=4000 --screenshot="$(pwd -W)/og-cover.png" "file:///$(pwd -W)/og.html"
python -c "from PIL import Image; Image.open('og-cover.png').convert('RGB').save('og-cover.jpg', quality=86, optimize=True, progressive=True)"
rm og.html og-cover.png
```

暫存的 `og.html` 只是把內頁隱藏，讓封面置中；星星與雪花位置是隨機的，每次截圖略有不同。

## 檔案結構

```text
.
├── index.html     # 賀卡本體（HTML + CSS + JavaScript）
├── og-cover.jpg   # 分享預覽用封面圖（1200×630）
└── README.md      # 本說明文件
```

`index.html` 內分成以下幾個區塊，各段開頭都有註解：

| 區塊 | 內容 |
| --- | --- |
| CSS：基礎與版面 | 背景、整體格線版面、聖誕樹的展開與位移動畫 |
| CSS：文字與金色動畫 | 標題字型、金色流光效果、逐字淡入的 `.letter` 動畫 |
| CSS：封面卡片 | 封面樣式、翻轉動畫、邊框流光、星星呼吸效果、按鈕 |
| CSS：響應式與減少動態 | 寬度 700px 以下改為單欄；尊重系統「減少動態效果」設定 |
| JS：開卡流程與逐字動畫 | 把文字拆成逐字元素、控制開卡與重播的時間軸 |
| JS：Canvas 繪圖 | 背景星空、雪花、流星，以及由粒子與螺旋光帶組成的聖誕樹 |

## 修改內容

### 祝福文字

祝福語寫在 `<section id="words">` 內各元素的 `data-copy` 屬性裡，程式會依序逐字播放：

```html
<div class="line" data-copy="感謝一路以來的信任與支持，"></div>
```

- 直接修改 `data-copy` 的文字即可；新增一行就複製一個 `<div class="line" data-copy="..."></div>`。
- 空的 `<p></p>` 用來分隔段落。
- 加上 `class="headline"` 的元素（目前是英文標題）在寫完後會轉成金色流光。

### 封面文字

封面內容在 `<button id="cover">` 裡，直接修改其中的文字即可，例如年份 `2026 CHRISTMAS` 與公司名稱。

### 顏色

| 用途 | 色碼 |
| --- | --- |
| 主要金色 | `#ffe0a0` |
| 邊框金色 | `#c9a66b` |
| 內文灰白 | `#d1d7df` |
| 背景深藍 | `#193346` → `#0a1220` → `#03050c` |

### 時間與數量

- 逐字速度：`prepare()` 中的 `delay += 45`（每個字間隔毫秒數）。
- 開卡時間軸：`cover.onclick` 中的 `2300`（聖誕樹移到左側）與 `3600`（開始顯示文字）。
- 粒子數量：`stars`（280）、`snow`（90）、`pts`（2800，聖誕樹粒子）。在效能較弱的裝置上可以調低。

## 相容性與無障礙

- 支援目前主流桌面與行動瀏覽器；高解析度螢幕最多以 2 倍解析度繪製。
- 系統開啟「減少動態效果」時，動畫會直接跳到結束狀態，背景與聖誕樹也停止轉動。
- 逐字拆開的文字會加上 `aria-label`，螢幕報讀器仍會讀出完整句子。
