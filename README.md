# MOSASAURUS // ASCII GLITCH

![MOSASAURUS hero](screenshots/mosasaurus_hero_3840x2160.png)

一隻用 **3D 低多邊形線框** 建構、再即時轉譯成 **ASCII 字元** 的遠古滄龍，結合故障藝術（Glitch Art）與 80 年代向量 CRT 的圖形復古主義風格。牠會追逐你的游標、張嘴咬合，被聲納掃到時受驚逃竄。

單一 HTML 檔、無任何外部依賴，打開即可執行。

---

## 特色

- **3D 幾何線框滄龍**：18 個截面環 × 8 邊的低多邊形網格，透視投影、背面剔除、平面光照；可開合的下顎、上下利齒、眼睛與眉骨、頸部摺皺、四片划動的鰭與下葉較大的尾鰭。
- **雙層 ASCII 採樣**
  - 結構線 / 稜角 → 最密集字元 `@ M W # 8 &`，鮮紅 `#FF0000`
  - 結構內部陰影 → `. , : ; i` 有序抖色點陣排線，暗橘 `#993300`
  - 背景 → 約 8% 的稀疏暗紅 `#220500` 點
- **故障藝術**：橫向切片錯位、紅 / 綠通道分離虛影、綠 / 青半透明橫條、方塊雜訊字元、字元隨機跳變，以及作用在主體上的**線條撕裂**（局部縱向拉伸 + 斷線）。
- **數位故障像素字體**：內建 5×7 像素字型（A–Z、0–9、部分符號），用於標題、深度讀數與警告文字，附 RGB 錯位與列位移效果；ASCII 主標題帶復古立體擠出。
- **戰術 HUD**：聲納掃描、深度 / 航速 / 航向、行為狀態、十六進位資料流、聲納回波波形、目標鎖定框。
- **高效能**：WebGL 兩段式渲染（字元格雜訊場 → 全螢幕字元合成），HUD 靜態層快取、數值 10 Hz 節流，低於 45 FPS 時自動降低渲染解析度。

## 互動方式

| 操作 | 效果 |
|---|---|
| 移動滑鼠 / 手指拖曳 | 綠色十字是「誘餌」，滄龍會追過去；靠近時張嘴，碰到吻端就咬下（`BITE!`） |
| 點擊 / 點一下畫面 | 發出聲納波；波前掃到滄龍時牠會受驚（`SONAR CONTACT`）、觸發大故障並高速逃離 |
| `G` / 空白鍵 / **GLITCH!** | 手動觸發故障爆發 |
| `H` / **HUD** | 顯示 / 隱藏 UI 疊層 |
| `R` / **RESET** | 回到預設：MOSASAURUS 文字、紅橘配色、清除圖片、滄龍回到中央 |
| 文字框 + **APPLY** / Enter | 更換底部 ASCII 主標題（英數字與 `- . / : ! ? %`）；清空則只顯示滄龍 |
| **IMAGE** / 拖放圖片 | 圖片轉成 ASCII 背景，滄龍照樣在上面游 |
| 配色選單 | `ABYSS RED`（預設紅橘）/ `MATRIX`（綠）/ `MONO`（黑白） |

## 展示 / 截圖模式

在網址後加上 hash 即可進入固定構圖（不跑追逐 AI、使用固定的輕度故障造型），方便錄影或截圖：

| 網址 | 用途 |
|---|---|
| `index.html#shot=demo` | 完整 UI 展示（含控制列、誘餌游標、聲納波） |
| `index.html#shot=hero` | Hero 封面（隱藏控制列） |
| `index.html#shot=icon` | 方形 Icon 封面（頭部特寫 + 像素字標，建議以正方形視窗開啟） |

## 截圖

| 展示 | Icon |
|---|---|
| ![Showcase](screenshots/mosasaurus_showcase_1920x1080.png) | ![Icon](screenshots/mosasaurus_icon_1024.png) |

| 檔案 | 尺寸 | 用途 |
|---|---|---|
| `screenshots/mosasaurus_hero_3840x2160.png` | 3840 × 2160 | 市場展示 Hero 封面 |
| `screenshots/mosasaurus_showcase_1920x1080.png` | 1920 × 1080 | 功能展示 |
| `screenshots/mosasaurus_icon_1024.png` | 1024 × 1024 | Icon / 方形封面 |

## 執行

- 直接用瀏覽器開啟 `index.html`，或部署到任何靜態網站空間（GitHub Pages、itch.io HTML5、Netlify 等）。
- 需要支援 **WebGL** 的瀏覽器；不支援時會顯示提示訊息。
- 已在桌面版 Chrome 測試；行動裝置與 Safari / Firefox 尚未完整測試。

## 檔案結構

```
├── index.html          # 主程式（單檔，含 HTML / CSS / JS / GLSL）
├── README.md
└── screenshots/
    ├── mosasaurus_hero_3840x2160.png
    ├── mosasaurus_showcase_1920x1080.png
    └── mosasaurus_icon_1024.png
```

## 技術摘要

- **離屏底圖**：每幀以 Canvas 2D 將 3D 網格繪到 `cols × rows` 的小畫布，通道編碼為 R = 結構線、G = 陰影、B = 高光。
- **Pass 1（字元場）**：GLSL 片段著色器逐字元格決定字元與色階，含 3D Simplex 雜訊、4×4 Bayer 抖色、聲納波與線條撕裂。
- **Pass 2（合成）**：逐像素查字元圖集，套用切片錯位、通道分離、色條、掃描線與暗角。

## 致謝

- 3D Simplex noise GLSL 實作：Ashima Arts / Stefan Gustavson（MIT License）。
