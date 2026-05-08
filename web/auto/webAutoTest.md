# 瀏覽器自動化、測試與爬蟲工具完整指南

## TL;DR

- **開源工具的兩大主流陣營**：以 Microsoft Playwright（多瀏覽器、多語言、現代化測試與爬蟲）和 Selenium WebDriver（最廣泛瀏覽器/語言支援、業界標準）為核心，再加上 Cypress（前端開發者體驗最佳）、Puppeteer/Pyppeteer（Chrome/Chromium 自動化與 PDF/截圖）、WebdriverIO、TestCafe、Nightwatch 等 JavaScript 框架。
- **爬蟲與商業工具各有專長**：爬蟲領域以 Scrapy（高效抓取）+ BeautifulSoup（HTML 解析）+ Crawlee/Apify（整合式平台）為主；UI/E2E 商業工具則包括 Katalon、TestComplete、Ranorex、mabl，以及雲端平台 BrowserStack、Sauce Labs、LambdaTest（TestMu AI）。
- **2025–2026 年 AI 瀏覽器代理（agent）崛起**：Browser Use、Stagehand（Browserbase）、Skyvern、OpenAI Operator、Perplexity Comet 等 AI 工具透過 LLM 與電腦視覺執行自然語言指令的瀏覽器自動化，特別適合處理版面變動頻繁、難以維護傳統 selector 的場景。

---

## Key Findings

| 工具類別 | 代表工具 | 主要特色 |
|---|---|---|
| 多瀏覽器測試框架（程式碼導向，開源） | Playwright、Selenium、Cypress、WebdriverIO、TestCafe、Nightwatch | E2E 測試、自動等待、跨瀏覽器、CI/CD 整合 |
| Chrome/Chromium 自動化 | Puppeteer、Pyppeteer、Puppeteer Sharp | PDF/截圖、爬蟲、Headless Chrome |
| 行動裝置自動化 | Appium | iOS/Android 原生、混合、Web App，使用 W3C WebDriver 協定 |
| 純爬蟲 / 資料抓取 | Scrapy、BeautifulSoup、Requests-HTML、Crawlee、Apify、Firecrawl | 大規模爬取、HTML 解析、反封鎖、Proxy 輪替 |
| 商業 / 企業級測試平台 | Katalon Studio、SmartBear TestComplete、Ranorex、Tricentis Tosca、mabl、Testim、Perfecto | 低代碼、record & playback、AI self-healing、桌面/Web/Mobile 整合 |
| 雲端跨瀏覽器/裝置平台 | BrowserStack、Sauce Labs、LambdaTest（TestMu AI）、AWS Device Farm、TestingBot | 真實裝置雲、平行執行、Selenium/Playwright/Cypress/Appium grid |
| 視覺回歸測試 | Applitools Eyes、Percy、Chromatic、Happo、BackstopJS | UI 截圖比對、AI 視覺檢測 |
| AI 瀏覽器代理 / Agentic | Browser Use、Stagehand、Skyvern、OpenAI Operator、Perplexity Comet、Browserbase、Firecrawl Browser Sandbox | 自然語言指令、電腦視覺、layout-resistant |
| 無代碼自動化 / RPA | Browserflow、Axiom.ai、UI.Vision、Bardeen、UiPath、Automation Anywhere、Power Automate | 拖拉式介面、業務流程自動化 |

---

## Details

### 一、與 Playwright-CLI 同類的開源測試與自動化框架

#### 1. Playwright（Microsoft）
- **語言支援**：JavaScript/TypeScript（主流）、Python、Java、.NET（C#），均為官方維護綁定。
- **瀏覽器**：Chromium、Firefox、WebKit（Safari 引擎）以單一 API 控制，並支援 Chrome/Edge 已安裝版本與行動裝置 emulation。
- **特色**：自動等待（auto-waiting）、Browser Context（每測試獨立 session 達成快速平行）、Codegen 錄製、Trace Viewer、Inspector、HTML Reporter、原生平行執行。
- **適合場景**：跨瀏覽器 E2E、現代 SPA 測試、JavaScript 重應用爬蟲、視覺與 API 整合測試。
- **優點**：穩定性與速度業界領先（多項基準測試最快，平均 ~4.5 秒）；GitHub 70,000+ 星；NPM 週下載量自 2024 年中起以 20–30M 超越 Cypress。
- **缺點**：相對較新、社群資源仍在成長；行動原生 App 支援不如 Appium。

#### 2. Selenium（含 WebDriver、Grid、IDE）
- **語言支援**：Java、Python、C#、Ruby、JavaScript（Node.js）、Kotlin、PHP、Perl 等，採 W3C WebDriver 標準協定。
- **瀏覽器/平台**：Chrome、Firefox、Safari、Edge、Opera、IE；可在 Windows、macOS、Linux 執行。
- **特色**：歷史最久（2004 年起）、生態最龐大、Selenium Grid 用於分散式平行測試、企業整合最成熟。
- **適合場景**：跨瀏覽器測試（包含舊版 IE）、企業既有測試套件、需要多語言團隊協作的專案。
- **優點**：無與倫比的相容性、社群資源最豐富、多家雲端平台原生支援。
- **缺點**：架構偏舊（依賴 driver 中介層）、自動等待支援較弱（4.6 起改善）、易產生 flaky 測試、配置與除錯較繁瑣。

#### 3. Cypress
- **語言支援**：JavaScript / TypeScript（僅此兩者）。
- **瀏覽器**：Chromium 系列（Chrome、Edge）、Firefox；不支援 Safari/WebKit、IE；無原生多 tab、跨 origin 限制嚴格。
- **特色**：在瀏覽器內以同一 event loop 執行測試 → time-travel debugging、即時 reload、互動式 Test Runner、零配置上手。
- **適合場景**：單一網域 SPA、前端 React/Vue/Angular 開發者進行元件與 E2E 測試、需要極佳本地除錯體驗。
- **優點**：開發者體驗 (DX) 優異；豐富文件與 plugin；2026 起整合 AI（cy.prompt() 自然語言、自我修復 selector）。
- **缺點**：執行速度最慢（基準測試平均 9.4 秒）、不支援多 tab、無原生平行執行（須配合 Cypress Cloud 或第三方 split）、Cypress Cloud 為付費 SaaS。

#### 4. Puppeteer（Google）
- **語言支援**：Node.js（官方）；Pyppeteer 為 Python 非官方移植，PuppeteerSharp 為 .NET port。
- **瀏覽器**：主要為 Chrome / Chromium，亦透過 DevTools Protocol 支援 Firefox。
- **特色**：低階自動化函式庫，非完整測試框架；page.pdf()、page.screenshot()、stealth plugin。
- **適合場景**：產生 PDF、抓取 SPA 截圖、Chrome 專屬效能監控、輕量爬蟲、SEO 稽核。
- **優點**：API 簡潔、執行快速、Google 維護穩定。
- **缺點**：僅限 Chromium 系；無內建 test runner 或 assertion；正式測試上 Playwright 已可視為其多瀏覽器的演進。

#### 5. Pyppeteer
- Puppeteer 的非官方 Python port（async/await 風格）。
- 最後正式發行 1.0.2（2022 年 1 月），更新緩慢；新專案建議改用 Playwright Python 或 Selenium。
- 適合 Python 團隊只需 Chrome 自動化、產生截圖/PDF、簡單爬蟲的情境。

#### 6. WebdriverIO
- 基於 WebDriver 與 DevTools 雙協定的 Node.js 框架，可使用 Mocha、Jasmine、Cucumber + Chai。
- 特色：高度可擴充的 service/plugin 生態、與 Appium 整合佳，可同時測 Web 與行動 App。
- 缺點：設定較繁瑣，文件偶有不一致。

#### 7. TestCafe（DevExpress）
- JavaScript / TypeScript，不依賴 WebDriver，透過 proxy 改寫頁面執行；零組態、原生平行、跨瀏覽器（包含行動）。
- 缺點：API 設計與主流 Playwright/Cypress 略有差異；Dashboard 啟動慢；與其他工具相比，網路請求 mock 設定較麻煩。

#### 8. Nightwatch.js
- 基於 Selenium WebDriver，內建 BDD-style 斷言（Chai-like），支援 Page Object Model。
- 適合 Selenium 用戶想要更簡潔語法者；對 Cucumber 支援不如其他主流工具。

---

### 二、Chrome 同源工具與 PDF/截圖

| 工具 | 用途 |
|---|---|
| `page.screenshot()`（Puppeteer/Playwright） | 全頁截圖、區域截圖、視覺回歸 baseline |
| `page.pdf()` | 將 HTML 渲染為 PDF（支援 header/footer template、頁碼） |
| Puppeteer + Stealth Plugin | 反偵測爬蟲、cookie banner 處理 |
| Doppio、Browserless、ScrapingBee | 把 Puppeteer/Playwright 包裝成託管 API（按量付費）|

---

### 三、爬蟲導向工具

#### 1. Scrapy（Python）
- **特色**：完整 spider 框架、async 引擎、middleware、pipelines、內建 request queue 與 export（JSON/CSV/XML）。Scrapy 2.7 起改用 asyncio，效能可較舊版提升約 40%。
- **優點**：大規模抓取最快、自動 follow links、proxy 輪替（搭配 scrapy-rotating-proxies）。
- **缺點**：學習曲線陡、不執行 JavaScript（需搭配 Splash 或 scrapy-playwright）。

#### 2. BeautifulSoup + Requests
- 純 HTML/XML 解析器，搭配 Requests/HTTPX 為入門級爬蟲利器；對髒亂 HTML 容錯佳。
- 缺點：無 JS 渲染、無爬蟲管線，適合小型/一次性任務。

#### 3. Crawlee（Apify，JS/TS 與 Python 雙版）
- 開源 web scraping 與瀏覽器自動化函式庫，整合 Cheerio、JSDOM、Playwright、Puppeteer 與 BeautifulSoup。
- 特色：HTTP 與 headless 統一介面、智慧 fingerprint 與 session pool、proxy 輪替、AdaptivePlaywrightCrawler 自動決定是否需要 JS 渲染。
- 可一鍵部署至 Apify 平台，享 Actor、排程、儲存與 webhook。

#### 4. 其他 Python 爬蟲庫
- **Requests-HTML**：Requests + BeautifulSoup + Pyppeteer 三合一，便於小型 JS 渲染。
- **Selenium**：通用瀏覽器自動化，可進行爬蟲，但較重、易被 anti-bot 偵測。
- **Playwright (Python)**：對 SPA、shadow DOM、auto-wait 處理佳，是 Selenium 的現代替代品。

#### 5. 託管/SaaS 爬蟲服務
- **Scrapfly**、**ScrapingBee**、**Bright Data**、**ZenRows**：提供反偵測、CAPTCHA 解決、TLS fingerprint 偽裝、付費 proxy 池。
- **Firecrawl**：開源 + 託管平台，將網站轉成 LLM/RAG 友善的結構化資料；2026 推出 Browser Sandbox（agent 用託管瀏覽器）。
- **Apify Store**：600+ 預製 Actor（Amazon、Instagram、Google Maps、TikTok 等）。

---

### 四、商業/企業級 UI 測試工具

| 工具 | 廠商 | 特色 | 價位（公開資料） |
|---|---|---|---|
| Katalon Studio / Platform | Katalon | Web、API、Mobile、Desktop 一站式；支援 record & playback 與 Groovy/JS scripting；TrueTest AI 自動產生測試 | 免費版+付費，從約 $84/使用者/月起；平台從 $208/月起 |
| TestComplete | SmartBear | 強大的 object recognition；支援 Windows desktop、Web、Mobile；AI self-healing；與 ReadyAPI 整合 | Base $2,058 起、Pro $4,799 起 |
| Ranorex Studio | Ranorex | 桌面（WPF/WinForms/Delphi）強項；C#/VB.NET scripting；僅 Windows 主機 | 約 $2,800/單一授權，浮動授權另計，全套年約 $4,650 |
| Tricentis Tosca | Tricentis | Model-based 無腳本；強整合測試管理與性能；2022 收購 Testim | 報價制 |
| mabl | mabl | 雲端 SaaS、AI 低代碼、自動修復 | 訂閱制 |
| Perfecto | Perforce | 大型真實行動裝置雲、企業級 | 自 $125/月起 |
| Eggplant | Keysight | Computer vision 與 model-based testing，IoT/嵌入式 | 報價制 |

> 商業工具優勢：低代碼/無代碼、AI self-healing、整合測試管理（ALM/Jira）、原廠支援與 SLA；劣勢：授權費用高、CI/CD 與 cloud-native 整合靈活度通常不及開源框架、平台鎖定。

---

### 五、雲端跨瀏覽器 / 裝置測試平台

| 平台 | 特色 |
|---|---|
| **BrowserStack** | 20,000+ 真實行動裝置與 3,500+ 瀏覽器/OS 組合；整合 Percy（視覺）、Accessibility Testing、Test Observability；對 Selenium/Playwright/Cypress/Puppeteer/Appium 皆支援 |
| **Sauce Labs** | Selenium、Appium 創始人創立；強合規（SOC 2/3、ISO 27001、GDPR）；AI Insights；強 Selenium、Appium 整合 |
| **LambdaTest（2026 改名 TestMu AI）** | 性價比高、HyperExecute 加速、Kane AI；SmartUI 視覺測試 |
| **TestingBot** | 預算友善的替代方案，支援 Selenium/Playwright/Cypress、真機 |
| **AWS Device Farm** | AWS 生態中最便宜的選項，但設定複雜、文件薄、社群支援少 |
| **CrossBrowserTesting** | SmartBear 旗下，與 TestComplete/ReadyAPI 整合 |

---

### 六、行動 App 自動化：Appium

- 採 W3C WebDriver 協定的 client-server 架構，由 Sauce Labs 維護。
- 透過 driver 機制（XCUITest for iOS、UIAutomator2/Espresso for Android、Windows driver、Mac2 driver、TV 平台等）將標準指令轉成原生自動化呼叫。
- **語言**：Java、Python、Ruby、JavaScript、C#、PHP（與 Selenium 同生態）。
- **適合**：iOS/Android 原生、混合、Mobile Web App，可與 Selenium grid 同等部署於 BrowserStack、Sauce Labs、LambdaTest。
- 與 Playwright 的差異：Playwright 主攻桌面瀏覽器與 mobile emulation；真實 iOS/Android App 仍以 Appium 為主流。

---

### 七、視覺回歸測試（VRT）

- **Applitools Eyes**：Visual AI（不是純像素比對），支援所有主要框架 SDK，AI 抑制噪音佳；定價偏高且需洽詢。
- **Percy（BrowserStack）**：DOM-snapshot 為主、與 CI/CD/PR 整合流暢；免費 5,000 截圖/月，付費約 $149/月起。
- **Chromatic**：Storybook 元件級視覺測試最佳搭檔。
- **Happo**：跨真實瀏覽器（含 IE11）視覺測試。
- **BackstopJS、Wraith、Reflect、Testplane**：開源/免費替代。
- **TestMu SmartUI、Sauce Visual**：整合於各自雲端平台。

---

### 八、AI 瀏覽器代理 / Agentic Automation（2025–2026 新興類別）

| 工具 | 模型 | 重點 |
|---|---|---|
| **Browser Use**（Python，~50,000+ ⭐） | LLM agent loop + DOM/視覺混合 | 開源、Python 生態完整、適合自主多步任務 |
| **Stagehand**（TypeScript，Browserbase 出品） | Playwright + LLM 原語（act/extract/observe） | 確定性 Playwright 腳本中插入 AI 動作；caching 後重複工作流成本可趨近於零 |
| **Skyvern**（Python，~21,000 ⭐） | 視覺 LLM + Playwright | 不依賴 DOM/XPath；對版面變動有彈性；內建 2FA/CAPTCHA、workflow builder；WebVoyager 基準 85.8% |
| **Browserbase / Steel / Hyperbrowser** | 託管雲瀏覽器基礎設施 | 反偵測、CAPTCHA、proxy 輪替、session 錄影；可搭配 Playwright/Puppeteer/Selenium |
| **OpenAI Operator、Perplexity Comet、ChatGPT Atlas、Dia** | 消費級瀏覽器代理 | 自然語言處理日常網頁任務（訂機票、購物、研究） |
| **Firecrawl Browser Sandbox** | 託管瀏覽器 + 結構化擷取 API | 為 AI agent 設計、零本地設定 |

> 註：相較於傳統工具，AI 工具在新網站上成功率約 70–85%，但對 UI 變動容忍度高；Playwright 仍以 ~100% 確定性勝出於已知頁面。許多生產團隊採取「組合策略」：Playwright 跑大量、Stagehand 跑重複工作流、Skyvern 處理疑難頁面。

---

### 九、無代碼 / 低代碼與 RPA

- **Browserflow、Axiom.ai、UI.Vision RPA**：Chrome 擴充功能 / 視覺錄製，適合非開發者。
- **Bardeen AI、Magical**：個人生產力導向、表單自動化。
- **UiPath、Automation Anywhere、Microsoft Power Automate**：企業級 RPA，跨應用程式（不限瀏覽器）流程自動化，授權昂貴但具企業級治理與審計。

---

### 十、語言覆蓋速查

| 語言 | 主要選擇 |
|---|---|
| JavaScript/TypeScript | Playwright、Cypress、Puppeteer、WebdriverIO、TestCafe、Nightwatch、Crawlee、Stagehand |
| Python | Playwright Python、Selenium、Pyppeteer、Scrapy、BeautifulSoup、Crawlee for Python、Browser Use、Skyvern |
| Java | Selenium、Playwright Java、Appium |
| C# / .NET | Selenium、Playwright .NET、PuppeteerSharp、TestComplete、Ranorex |
| Ruby | Selenium、Appium、Capybara |
| Go | Rod、chromedp（社群維護的 Chrome DevTools 客戶端） |

---

### 十一、開源 vs 商業比較總覽

| 面向 | 開源工具（Playwright、Selenium、Cypress、Scrapy、Crawlee 等） | 商業工具（Katalon、TestComplete、Ranorex、Tosca、mabl、Sauce Labs 等） |
|---|---|---|
| 授權費用 | 免費 | 中至高（單機 $1.8K~$5K/年；雲端 $100~$1,000+/月） |
| 學習曲線 | 需程式能力；社群文件豐富 | 低代碼介面、適合 mixed-skill 團隊 |
| 客製彈性 | 極高，可寫任何邏輯 | 受限於平台抽象，深度客製仍需程式碼 |
| 維護負擔 | 自行維護框架、selector、CI 基礎設施 | 廠商提供 self-healing、AI object recognition |
| 社群與生態 | Selenium/Playwright 最龐大 | 廠商支援 SLA、認證、教育訓練 |
| 跨瀏覽器/裝置雲 | 自架 Selenium Grid 或自行部署 | 雲端平台原生提供（BrowserStack、Sauce Labs、LambdaTest） |
| AI / 視覺 / 自我修復 | 須整合第三方（Applitools、Percy） | 多數已內建（mabl、Testim、TestComplete Intelligent Quality） |
| 適合對象 | 工程師、QA developer、爬蟲團隊、新創 | 企業 QA 部門、混合技能團隊、需嚴謹合規與廠商支援者 |

---

### 十二、選型建議流程

1. **明確使用場景**：E2E 測試、單元/元件測試、爬蟲、PDF/截圖、行動 App、流程自動化 / RPA。
2. **瀏覽器與裝置覆蓋**：是否需要 Safari/WebKit、IE/舊版、行動原生 App。
3. **團隊語言**：Python/JS 取向 → Playwright/Cypress/Crawlee；多語言企業 → Selenium。
4. **執行規模**：小型本地 → Cypress/Playwright；大規模平行 → Playwright + 雲端 grid 或 Sauce/BrowserStack。
5. **預算與支援**：開源足夠 → Playwright + Percy/Applitools 免費層；要 SLA → Katalon、TestComplete、mabl。
6. **AI / 動態頁面需求**：版面常變、需要自然語言指令 → Browser Use、Stagehand、Skyvern、Cypress AI、TestMu Kane AI。

---

## Caveats

- **基準測試數據因情境而異**：本文引用的「Playwright ~4.5 秒、Cypress ~9.4 秒」來自第三方基準（Better Stack、Empathy First Media），不同網站、測試長度與機器規格會明顯改變結果；Checkly 在較長套件中觀察到差距會縮小。
- **GitHub Star 與 NPM 下載數字**會隨時間變動；本文所引用的 Playwright 70K+ ⭐、Cypress 46K ⭐、Browser Use 50K+ ⭐ 等為各原始來源於 2025–2026 年所公布之近期數據。
- **價格資訊**取自各廠商公開頁面或第三方比較文章（Ghost Inspector、AltexSoft、Katalon、SmartBear），實際報價可能依授權數、區域、合約條件變動，建議直接洽詢供應商。
- **Pyppeteer 已停滯維護**：最後正式版 1.0.2（2022 年 1 月），新專案不建議採用；可改用 Playwright Python 或 Selenium。
- **Playwright-CLI 的定位**：與大眾熟知的 Playwright Codegen / Playwright Test runner 不同，`@playwright/cli` 是 Microsoft 為 AI coding agent（Claude Code、Copilot、Cursor 等）推出的指令式 CLI（snapshot 存檔而非塞入 LLM context），與 Playwright MCP 互補；本文涵蓋的「替代品」涵蓋整個瀏覽器自動化生態，而不僅限於 agent CLI；若您要找的是 agent 專用 CLI 替代品，可特別關注 Browser Use、Stagehand、Skyvern 與 Browserbase 等 AI agent 工具。
- **AI 瀏覽器代理仍處於快速變動期**：成功率、定價、商業模式（如 Stagehand 與 Browserbase 雲服務的綁定、Skyvern 的 SSPL/AGPL/商業授權）皆在演進，採用前請評估資料隱私（許多工具會將頁面送至第三方 LLM）、token 成本與長期可用性。
- **跨地區與合規考量**：Sauce Labs / BrowserStack 雖具 SOC 2、ISO 27001 等認證，但部分受監管產業（金融、醫療、政府）仍可能要求自架；中國大陸地區存取部分 SaaS 工具會有網路限制。
- **資訊截止日**：本報告依據 2025–2026 年公開來源整理，部分描述如「Cypress 在 2026 年加入 cy.prompt() 與自我修復」、「LambdaTest 於 2026 年 1 月改名 TestMu AI」、「Cursor、Claude Code 採用 playwright-cli」係出版品所載；如需最新版本資訊，請再行查證官方文件。