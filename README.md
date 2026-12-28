# 臺中市政府資料開放平臺前端

[![image](https://img.shields.io/github/license/Naereen/StrapDown.js.svg)](https://opensource.org/licenses/MIT) [![image](https://img.shields.io/badge/node.js-v18.x-green.svg)](https://nodejs.org/en) [![image](https://img.shields.io/badge/Vue-2.x-green.svg)](https://vuejs.org/) [![image](https://img.shields.io/badge/Nuxt-2.x-green.svg)](https://nuxtjs.org)

## 簡介

本專案為[臺中市政府資料開放平臺](https://opendata.taichung.gov.tw/)前端開源，透過開源程式提供政府機關或民間團體，共同為政府開放資料盡一份心力。

本平臺採用 [Vue.js](https://vuejs.org/) 框架開發，使用了 [Nuxt.js](https://nuxtjs.org/) 框架進行 SSR(Server Side Rendering) 的開發，開發語言則使用了 [TypeScript](https://www.typescriptlang.org/)，並以 [Piman](https://www.npmjs.com/package/@yasai/piman) 作為UI框架，另外，也通過了無障礙網路空間服務網的 (Accessibility) 的 Freego 測試。

### 開源範圍

本專案僅包含前端畫面，頁面內容為寫在程式中的範例資料，未串接後端 API。搜尋、篩選、排序、分頁、下載、評分及留言等功能只提供畫面與操作介面，需自行介接後端才能運作。

## 開發環境&安裝

本專案開發環境和主要套件版本如下：

- [Node.js](https://nodejs.org/en/) v18.12.0 以上、低於 v19.0.0
- npm v6.0.0 以上
- [Nuxt.js](https://nuxtjs.org/) v2.18.1
- [Vue.js](https://vuejs.org/) v2.6.14
- [TypeScript](https://www.typescriptlang.org/) v4.2.4

套件的實際安裝版本以 `package-lock.json` 為準。

建議使用 vscode 作為開發工具，並能安裝 vue 相關套件來做輔助。

### 環境變數

git clone 下來後，於專案目錄下新增 `.env` 檔案(內容可參考 `.env.example`)，可設定的環境變數如下：

| 名稱 | 用途 |
| ---- | ---- |
| NUXT_ENV | 標示目前的環境階段，目前程式中未使用
| NUXT_PUBLIC_BASE_URL | 前台網址，用於社群分享的 `og:url`、`twitter:url`
| WEBSITE_NAME | 網站名稱，用於頁面標題和社群分享標題
| WEBSITE_DESCRIPTION | 網站描述
| WEBSITE_KEYWORDS | 網站關鍵字

環境變數會在建置時寫入程式，修改 `.env` 後需重新執行 `npm run build` 才會生效。

### 開發

```bash
npm install
npm run dev
```

於 <http://localhost:3000/> 即可看到本專案的前台畫面。

### 正式建置與啟動

```bash
npm ci
npm run build
npm run start
```

預設使用 3000 port，可用環境變數 `PORT` 指定其他 port。

## 專案說明

本專案的主要目錄結構如下：

assets - 放置需經建置處理的靜態資源，如圖片、CSS樣式表等

components - 放置 Vue 元件

layouts - 放置頁面的版型

pages - 放置頁面

plugins - 放置js插件

static - 放置公開的靜態資源，檔案會直接對應到網站根目錄；如需網站圖示，可將 favicon.ico 放在此處

store - 放置 Vuex 狀態管理程式，目前未使用

types - 放置供TypeScript辨識用文件

## 維護說明

### 介接後端資料

範例資料寫在各頁面和元件的 `setup()` 中，介接後端時請改為呼叫 API 取得：

| 檔案 | 範例資料 |
| ---- | ---- |
| pages/index.vue | 首頁的資料集列表、分類和文字雲
| pages/categories.vue | 分類專區
| pages/dataset/index.vue | 資料集列表和篩選條件，網址參數 `q`、`tags` 尚未用於篩選
| pages/dataset/_id.vue | 資料集內容、預覽資料和留言
| components/theAsideSection.vue | 相關資料集
| components/theDashboardList.vue | 首頁統計數字
| components/theSearchbar.vue | 熱門關鍵字
| components/theFooter.vue | 網站瀏覽人次

### 版本發布

1. 於 `CHANGELOG.md` 記錄本次異動，並更新 `package.json` 和 `package-lock.json` 的版本號。
2. 建立對應版本的 Git tag，例如 `v1.0.1`。
3. 產生發布檔案和 Checksum，並一併提供：

```bash
git archive --format=zip --output=tccod-opensource-1.0.1.zip v1.0.1
sha256sum tccod-opensource-1.0.1.zip > tccod-opensource-1.0.1.zip.sha256
```

### 常見問題

- 安裝時出現 `EBADENGINE` 警告：Node.js 或 npm 版本不符，請改用 Node.js v18.12.0 以上的 v18 版本。
- 安裝時出現 `E404`：請確認 `package-lock.json` 中的套件網址皆為 `https://registry.npmjs.org/`，避免寫入內部套件庫的網址。
- 修改 `.env` 後畫面沒有變化：請重新建置後再啟動。

## License

本專案使用了 [MIT](https://opensource.org/licenses/MIT) License

本專案有使用到的套件:
| Name | License | Description |
| ---- | ------- | ----------- |
| Vue.js | MIT | 本專案使用的前端框架
| Nuxt.js | MIT | 本專案使用的 Vue SSR 框架
| @nuxtjs/composition-api | MIT | 於NUXT專案中添加不同的撰寫風格
| TypeScript | Apache-2.0 | 本專案使用的程式語言
| Piman | Apache-2.0 | 本專案使用的Vue UI framework
| ECharts | Apache-2.0 | 本專案使用的圖表套件
| Vuewordcloud | MIT | 本專案使用的文字雲套件
| Font Awesome Free | CC BY 4.0 | 本專案使用的資料集皇冠圖示
| Vue-countup-v2 | MIT | 本專案使用的數字計數套件
| Sass | MIT | 本專案所使用的 CSS 風格
| sass-loader | MIT | 於建置時處理 Sass 檔案
| cross-env | MIT | 可於NUXT專案設定多個環境變數

## 備註

本專案為臺中市政府資料開放平臺前端開源示範案例，議題(Issues)處理範圍為程式錯誤(Bug)，版本更新則以系統改版等重大變更為主。
