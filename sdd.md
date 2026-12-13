# 嵌入式新手入門課程落地頁 — 規格定義文件（SDD）

## 1. 專案概述
- **專案名稱**：嵌入式新手實驗室課程落地頁
- **目標受眾**：對硬體與嵌入式系統有興趣的程式初學者／零基礎轉職者
- **交付產物**：單一獨立 `index.html` 檔案（無須建置工具或外部相依）
- **視覺風格**：深色素人風（Dark Amateur / Indie Maker Style）

---

## 2. 技術規範與限制
1. **技術棧**：僅使用原生 HTML5、CSS3 與 Vanilla JavaScript。
2. **CSS 選擇器限制**：完全禁用 ID 選擇器（`#id`），全數使用 Class 選擇器（`.class`）。
3. **JavaScript 架構**：所有 JS 程式碼須集中撰寫於單一 `<script>` 標籤內。
4. **零外部相依**：不使用任何外部 JS 套件、CSS 框架或 CDN（字體採用系統原生字體堆疊）。
5. **事件綁定規範**：一律使用 `addEventListener()` 綁定互動事件，嚴禁使用 inline event（如 `onclick=""`）。
6. **插槽註解規範**：
   - HTML 區塊使用 `<!-- SECTION:<NAME>-START -->` 與 `<!-- SECTION:<NAME>-END -->`
   - CSS 區塊使用 `/* CSS:<NAME>-START */` 與 `/* CSS:<NAME>-END */`
   - JS 區塊使用 `/* JS:<NAME>-START */` 與 `/* JS:<NAME>-END */`

---

## 3. 視覺設計規格（深色素人風）

| 項目 | 規格說明 |
| :--- | :--- |
| **主背景色** | `#11161b`（深炭黑） |
| **卡片／區塊底色** | `#161c23` / `#171e25` |
| **邊框樣式** | `#28333d` 實線或虛線（模擬麵包板／工作桌質感） |
| **主強調色（CTA）** | `#f59e0b`（暖琥珀黃，Hover `#fbbf24`） |
| **輔助強調色（狀態／標籤）** | `#34d399`（LED 指示燈綠） |
| **主要文字色** | `#e6edf3` / `#f3f6f9` |
| **次要文字色** | `#9fb0c0` / `#a9b8c7` |
| **字體堆疊** | 系統無襯線字體 + `ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas`（標籤與代碼感文字） |
| **響應式斷點** | `@media (max-width: 768px)`：多欄格線改為單欄，導覽列切換為漢堡開合選單 |

---

## 4. 頁面區塊與文案規格

### 4.1 Header 區（導覽列）
- **品牌名稱**：嵌入式新手實驗室（搭配綠色發光 LED 圓點裝飾）
- **導覽連結**：關於教練（About）、課程範例（Skills）、實作作品（Projects）、預約試聽（Contact）
- **手機版行為**：寬度 `<= 768px` 時顯示「選單 ☰」按鈕切換展開／收合

### 4.2 Hero 區（首屏視覺）
- **氛圍定位**：溫暖陪伴、零基礎友善風
- **標籤**：`// BEGINNER_FRIENDLY_EMBEDDED_COURSE`
- **主標題**：從一顆 LED 燈開始，寫出你的第一個嵌入式程式
- **副標題**：不用怕硬體太難，手把手帶你認識開發板與感測器，零基礎也能輕鬆入門。
- **主 CTA 按鈕**：`我想了解課程`
- **次要按鈕**：`先看學員作品`
- **補充說明**：`✦ 小班陪伴・含課前準備清單`

### 4.3 About 區（講師背景與教學理念）
- **氛圍定位**：過來人陪伴、消除恐懼風
- **區塊標題**：過來人陪伴，消除對硬體的恐懼
- **講師背景故事**：
  > 我曾經也是看著電路圖就頭痛的純軟體工程師，花了許多時間才跨過硬體門檻。這幾年累積了多項物聯網與穿戴裝置的開發經驗後，決定把那些「當初沒人教、自己摸索很久」的眉角整理成新手聽得懂的語言。
- **教學核心理念**：
  > 不背艱澀的資料手冊（Datasheet），先看到畫面、先讓燈亮起來，再回頭補原理，用成就感帶動學習。遇到接線錯誤或程式卡關時，教練會陪你一起看懂除錯訊息，建立動手實作的自信。

### 4.4 Skills 區（課程程式範例）
- **氛圍定位**：經典入門 4 步驟（循序漸進）
- **區塊標題**：經典入門 4 步驟，循序漸進
- **技能清單**：
  1. **STEP 01｜GPIO 數位輸出 — 讓 LED 閃爍與呼吸燈**：認識腳位控制與基本迴圈，寫出硬體界的 Hello World。
  2. **STEP 02｜數位輸入與按鍵防彈跳 — 製作實體開關**：學會讀取按鈕狀態，並用程式解決機械開關的訊號雜訊。
  3. **STEP 03｜類比訊號讀取（ADC）— 感測環境光線與溫度**：把真實世界的連續變化轉換成電腦看得懂的數值。
  4. **STEP 04｜序列埠通訊（UART）— 讓開發板跟電腦對話**：在螢幕上印出感測器數據，學會嵌入式開發最實用的除錯技巧。

### 4.5 Projects 區（代表性作品展示）
- **氛圍定位**：生活實用小物 3 件組
- **區塊標題**：生活實用小物 3 件組
- **篩選分類**：全部作品（`all`）、感測應用（`sensor`）、互動控制（`interact`）
- **作品清單**：
  1. **桌面小夜燈（光敏電阻＋PWM）**［分類：`sensor`］
     - 簡介：天黑自動亮起、天亮自動熄滅，還能用旋鈕調整暖光亮度。
     - 學習重點：ADC 類比讀取、PWM 調光原理、電位器分壓接線。
  2. **植物澆水提醒器（土壤濕度感測＋LED 警示）**［分類：`sensor`］
     - 簡介：即時偵測盆栽乾燥程度，缺水時閃燈提醒，再也不怕忘記澆水。
     - 學習重點：門檻值判斷（Threshold）、非阻塞閃爍計時、感測器校正。
  3. **簡易數位計時器（按鍵＋OLED 螢幕）**［分類：`interact`］
     - 簡介：打造專屬的番茄鐘，按下實體按鈕開始 25 分鐘專注倒數。
     - 學習重點：按鍵防彈跳、I2C 螢幕文字顯示、狀態機切換（待機／倒數／暫停）。

### 4.6 Contact 區（報名表單與聯絡資訊）
- **氛圍定位**：極簡無壓力預約表單
- **區塊標題**：留下資料，免費領取課前準備清單與試聽連結
- **表單欄位**：
  1. `你的暱稱／姓名`（文字輸入框，必填）
  2. `常用 Email`（Email 輸入框，必填且須符合 Email 格式）
  3. `目前的基礎程度`（下拉選單，必選：`完全零基礎` / `寫過一點程式` / `想轉職試水溫`）
- **送出按鈕**：`送出預約`
- **聯絡資訊**：
  - 課程諮詢信箱：`hello@embedded-starter.tw`
  - 新手交流社群：`Discord：嵌入式新手互助會`

### 4.7 Footer 區與浮動元件
- **頁尾版權宣告**：`© 2026 嵌入式新手實驗室｜陪你點亮第一顆 LED 燈`
- **回到頂部按鈕**：固定於畫面右下角（`↑ 回到頂部`），向下捲動超過 `360px` 時顯示。

---

## 5. JavaScript 互動規格

所有互動邏輯包覆於 `document.addEventListener("DOMContentLoaded", ...)` 內，並透過 `.js-*` 專用類別綁定：

| 模組 | 觸發對象 | 互動行為 |
| :--- | :--- | :--- |
| **導覽列與捲動**（`JS:NAV`） | `.js-nav-toggle`、`.js-scroll-link` | 手機版點擊切換 `.nav-list-open` 並更新 `aria-expanded`；點擊導覽連結平滑捲動至對應區塊並自動收合手機選單。 |
| **Hero CTA**（`JS:HERO`） | `.js-hero-cta` | 點擊「我想了解課程」後，平滑捲動至 Contact 預約表單區塊（`.js-section-contact`）。 |
| **作品篩選與展開**（`JS:PROJECTS`） | `.js-filter-btn`、`.js-project-toggle` | 點擊分類按鈕切換顯示對應 `data-category` 的卡片；點擊「查看學習重點」切換 `.project-detail-open` 並更新按鈕文字為「收合學習重點」。 |
| **表單驗證**（`JS:CONTACT`） | `.js-contact-form` | 攔截預設 `submit` 事件，依序檢查姓名非空、Email 正則格式、程度已選擇；未通過顯示紅色錯誤提示，通過則顯示綠色預約成功訊息並重設表單。 |
| **回到頂部**（`JS:BACKTOTOP`） | `window` scroll、`.js-back-to-top` | 監聽 `scroll` 事件，當 `window.scrollY > 360` 時加上 `.back-to-top-visible`；點擊後平滑捲動回頁面頂部（`top: 0`）。 |

---

## 6. 插槽註解對照表

| 區塊 | HTML 插槽 | CSS 插槽 | JS 插槽 |
| :--- | :--- | :--- | :--- |
| 基礎樣式 | — | `CSS:BASE-START/END` | — |
| 頁首導覽 | `SECTION:HEADER-START/END` | `CSS:HEADER-START/END` | `JS:NAV-START/END` |
| 首屏 Hero | `SECTION:HERO-START/END` | `CSS:HERO-START/END` | `JS:HERO-START/END` |
| 關於講師 | `SECTION:ABOUT-START/END` | `CSS:ABOUT-START/END` | — |
| 課程技能 | `SECTION:SKILLS-START/END` | `CSS:SKILLS-START/END` | — |
| 作品展示 | `SECTION:PROJECTS-START/END` | `CSS:PROJECTS-START/END` | `JS:PROJECTS-START/END` |
| 聯絡預約 | `SECTION:CONTACT-START/END` | `CSS:CONTACT-START/END` | `JS:CONTACT-START/END` |
| 頁尾與回頂部 | `SECTION:FOOTER-START/END` | `CSS:FOOTER-START/END` | `JS:BACKTOTOP-START/END` |
| 響應式調整 | — | `CSS:RESPONSIVE-START/END` | — |
