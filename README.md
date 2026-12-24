# Robin 98

[English](#robin-98) ｜ [中文](#中文)

The portfolio site of Chen Wei He (Robin), a product manager with a front-end background. One page, in English and Mandarin, styled like a 1990s desktop.

**Live: [chenweihe.work](https://chenweihe.work/)** · [Mandarin](https://chenweihe.work/zh/)

[![Robin 98: a retro desktop with the Welcome window open](og-image.png)](https://chenweihe.work/)

## What's inside

- **Selected work**: 6 case studies in a file explorer
- **AI demos**: 5 bots to try by pressing buttons. They are scripted with sample data; no AI service is called
- **Desktop**: Start menu, taskbar, and windows you can drag and resize
- **Wireframe**: the grayscale plan the site was built from (Start → Display settings)
- **16 easter eggs**: hints are in `Spec.txt` on the desktop

## Built with

- HTML, CSS and plain JavaScript. No framework, no build step
- Pixel art drawn in code for this site
- Claude Code as pair programmer
- GitHub Pages for hosting

## Acceptance criteria

- Text contrast meets WCAG AA (4.5:1)
- No sideways scrolling on a 320px-wide phone
- Animations and the desktop pet are off when the system asks for reduced motion
- Demo and reference texts are in the HTML, so they can be read without JavaScript

## Run it locally

```bash
git clone https://github.com/robinhetw/robin98-website.git
```

Open `index.html` in a browser. There is nothing to install.

## Files

| Path | What it is |
| --- | --- |
| `index.html`, `zh/index.html` | The page in English and Mandarin |
| `css/tokens.css` | Colors, type sizes and other design tokens |
| `css/win98.css` | Windows, buttons and other retro components |
| `css/site.css` | Page layout |
| `js/desktop.js`, `js/effects.js` | Start menu, taskbar, windows, display settings |
| `js/explorer.js`, `js/demos.js` | Selected work, AI demos |
| `js/pet.js`, `js/extras.js` | Desktop pet, small tools, easter eggs |
| `img/`, `fonts/`, `files/` | Images, pixel font, résumé PDFs |
| `wireframe/` | The wireframe, in both languages |

## Privacy

The live site counts visits with Google Analytics. Open [chenweihe.work/?notrack](https://chenweihe.work/?notrack) once to turn it off in that browser. Easter egg progress stays in your browser's local storage.

## Credits

- Font: [Cubic 11](https://github.com/ACh-K/Cubic-11), SIL Open Font License 1.1 (`fonts/Cubic_11-OFL.txt`)
- The retro look is an homage. This site is not affiliated with Microsoft and uses no Microsoft logos, icons, fonts or sounds.

---

## 中文

何晨瑋（Robin）的作品集網站。前端工程師出身的產品經理。一頁式、中英雙語，外觀是 1990 年代的電腦桌面。

**網站：[chenweihe.work/zh](https://chenweihe.work/zh/)** · [英文版](https://chenweihe.work/)

[![Robin 98：復古桌面與歡迎視窗](og-image-zh.png)](https://chenweihe.work/zh/)

### 網站內容

- **精選案例**：6 個案例，放在檔案總管裡
- **AI 示範**：5 個可以按按鈕操作的機器人。內容是預先寫好的範例資料，不會連到 AI 服務
- **桌面**：開始選單、工作列，視窗可以拖曳和縮放
- **線框稿**：這個網站的灰階規劃稿（開始 → 顯示設定）
- **16 個彩蛋**：提示在桌面的「規格書.txt」

### 技術

- HTML、CSS、原生 JavaScript，沒有框架，也沒有建置步驟
- 像素圖都是為這個網站用程式畫的
- 與 Claude Code 協作開發
- 放在 GitHub Pages

### 驗收條件

- 文字對比達 WCAG AA（4.5:1）
- 320px 寬的手機不出現橫向捲軸
- 系統開啟「減少動態效果」時，動畫與桌面寵物都關閉
- 示範與推薦的文字都在 HTML 裡，沒有 JavaScript 也能讀

### 在本機執行

下載後用瀏覽器打開 `zh/index.html`，不需要安裝任何東西。檔案說明見上方的 [Files](#files)。

### 隱私

正式網站用 Google Analytics 統計瀏覽人數。開一次 [chenweihe.work/zh/?notrack](https://chenweihe.work/zh/?notrack)，就會在那個瀏覽器停止統計。彩蛋進度只存在你的瀏覽器裡。

### 授權與聲明

- 字型：[俐方體 11 號](https://github.com/ACh-K/Cubic-11)，SIL Open Font License 1.1（`fonts/Cubic_11-OFL.txt`）
- 復古外觀是致敬之作，與 Microsoft 無關，沒有使用 Microsoft 的標誌、圖示、字型或音效。
