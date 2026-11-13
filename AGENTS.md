# AGENTS.md — 專案總覽與指引

## 簡介

`t-list` 是一個 Vue 3 + TypeScript + Vite 開發的 **直播清單應用程式**，用於蒐集、過濾與展示直播串資訊。核心功能為從 Google Sheets 獲取 CSV 資料、解析並提供即時搜尋、過濾與互動式介面。

---

## 架構概述

```
t-list/
├── public/           # 靜態檔案 (favicon.svg, icons.svg)
├── src/
│   ├── components/   # Vue 3 SFC 组件
│   │   ├── StreamCard.vue     # 單条直播串卡片
│   │   ├── FilterBar.vue      # 過濾面板 (平台/源/年份/人氣/聯動)
│   │   └── SearchBar.vue      # 搜尋與選擇面板
│   ├── composables/   # 組合函式
│   │   └── useStreamData.ts  # 核心的資料存取與過濾邏輯
│   ├── types.ts        # TypeScript 型別定義
│   ├── style.css       # Tailwind CSS + Vue 过渡样式
│   ├── App.vue          # 主畫面 (Script + Template)
│   ├── main.ts          # 應用入口
│   └── style.css
├── tsconfig.json      # TypeScript 配置 (引用 app + node)
├── tsconfig.app.json  # Vue DOM 編譯配置
├── tsconfig.node.json # Node.js 編譯配置
├── vite.config.ts     # Vite 配置 (Tailwind + Vue 插件)
├── package.json       # 依赖与脚本
├── node_modules/      # 依賴套件 (gitignored)
├── dist/              # 組裝後輸出
├── public/            # 靜態檔案
├── README.md          # 專案簡介
├── .gitignore         # Git 忽略規則
└── .vscode/           # VS Code 設定 (僅推推薦建議)
    └── extensions.json
```

---

## 技術棧

| 層級 | 技術 | 用途 |
|------|------|------|
| 框架 | Vue 3 + `<script setup>` | 組件介面 |
| 語言 | TypeScript 6.0 | 編譯與型別安全 |
| 构建 | Vite 8.x | 開発伺服器 + 組裝 |
| CSS | Tailwind CSS 4.x | 快速样式 |
| 圖标 | Lucide Vue | SVG 圖標 |
| 網路 | ky | HTTP 請求 |
| 數據 | csv-parser | CSV 解析 |
| 搜尋 | fuse.js | 搜尋引擎 (僅用於未來計畫) |
| 儲存 | localStorage | 緩存資料 |
| 依賴版本 | Node 24.22.2 | Node.js 環境 |

---

## 資料來源與爬取

- **CSV 資料來源**: `https://docs.google.com/spreadsheets/d/1O0UMu-EMvgm5JPCyKQk_R-5sQOK7DQSEWhi0G47J9YQ/export?format=csv&gid=0`
- **解析流程**: CSV → `parseCSV` → `parseStreamRow` → `detectSource` → `parseURL`
- **資料預處理**:
  - 從 URL 解析直播串標題、平台、時間、類型 (實況存檔/影片/清單)
  - 判斷是否為 YouTube (含短串連結) 或 Twitch 格式
  - 計算縮圖 (YouTube 視頻 ID)
- **過濾欄位**: 平台、源 (YouTube/Twitch/other)、年份、人氣、聯動
- **搜尋欄位**: 串標題內容模糊搜尋

---

## 核心組件

### `App.vue`
- 接收 `useStreamData()` 提供的全部狀態與函式
- 組裝 `SearchBar` + `FilterBar` + `StreamCard`
- 處理載入/失敗/空資料狀態
- 使用 `TransitionGroup` 對卡片進行動畫

### `SearchBar.vue`
- 輸入串標題搜尋 + 選擇模式
- 支持 `v-model:query` 傳遞搜尋字串
- 選擇已選串標題後自動清除搜尋
- 彈窗下拉選單 + Esc 鍵關閉

### `FilterBar.vue`
- 三個下拉選單：平台 (checkbox)、源 (checkbox)、年份 (checkbox)
- 互動式過濾 (toggle multi-select)
- 人氣 / 聯動 個別切換按鈕
- 已選中項目以色態高亮 + 可移除按鈕
- 清除全部按鈕
- 支援 `disabled` 狀態

### `StreamCard.vue`
- 展示直播串標題、平台、時間、人氣/聯動標籤
- 顯示第一張 YouTube 縮圖 + 所有連結
- 不同源 (YouTube/Twitch) 與類型 (實況存檔/影片/清單) 不同色態
- 無連結時顯示 "無連結"

### `useStreamData.ts`
- **核心組合函式**：提供所有資料存取與過濾邏輯
- **緩存**: `localStorage` 暫存 CSV 資料，有效期 3 分鐘
- **請求**: `ky` 來自動獲取 CSV，預處理 `cache` 與 `error`
- **計算屬性**:
  - `availablePlatforms` — 唯一平台集合
  - `availableYears` — 倒序年份集合
  - `availableSources` — 唯一源集合
  - `filteredData` — 全部過濾結果
  - `activeChips` — 已選中項目列表 (用於渲染清除按鈕)
- **API**：`fetchAndParse()` → 獲取 CSV → 解析 → 緩存

### `types.ts`
- `URLSource`: `'youtube' | 'twitch' | 'other'`
- `URLType`: `'實況存檔' | '實況影片' | '實況清單' | '這啥'`
- `StreamURL`: `{ title, url, source, type }`
- `Stream`: 核心串資訊結構
- `FilterState`: 過濾條件集合

---

## 狀態管理

| 狀態 | 類型 | 位置 |
|------|------|------|
| `rawData` | `Ref<Stream[]>` | `useStreamData.ts` |
| `filteredData` | `ComputedRef<Stream[]>` | `useStreamData.ts` |
| `isLoading` | `Ref<boolean>` | `useStreamData.ts` |
| `error` | `Ref<string | null>` | `useStreamData.ts` |
| `searchQuery` | `Ref<string>` | `useStreamData.ts` |
| `selectedTitle` | `Ref<string | null>` | `useStreamData.ts` |
| `filters` | `Reactive<FilterState>` | `useStreamData.ts` |

所有狀態均透過 `reactive` / `ref` / `computed` 管理，**無使用 Pinia / Vuex**。

---

## 經濱流程

```
npm run dev         → Vite dev server (開發)
npm run build       → vue-tsc -b + vite build (組裝)
npm run preview     → Vite preview (本地伺服器)
```

- **開發模式**: Vite dev server + 熱 reload
- **組裝模式**: TypeScript 編譯 + Vite prod build
- **緩存**: `localStorage` 暫存 CSV (3 分鐘有效)
- **Node 環境**: 透過 `mise.toml` 固定為 `node = "24.22.2"`

---

## 編譯配置

| 檔案 | 用途 |
|------|------|
| `tsconfig.json` | 引用 `tsconfig.app.json` + `tsconfig.node.json` |
| `tsconfig.app.json` | Vue DOM 編譯，`noUnusedLocals`、`noUnusedParameters` 等 linting 開關 |
| `tsconfig.node.json` | Node.js 特定編譯配置 |
| `vite.config.ts` | 插件：TailwindCSS + Vue |

---

## 介面與互動行為

### 搜索
- 輸入即時模糊搜尋串標題
- 選中後彈窗自動彈出
- Esc 鍵關閉
- 選中後清除按鈕可移除選擇

### 過濾
- 點選 checkbox 切換過濾
- 多選同一項可以取消
- 移除單一項或全部清除

### 互動
- 選擇串標題觸發 `selectedTitle` 事件
- 移除 Chip 觸發 `removeChip` 事件
- 清除所有觸發 `clearAll` 事件

---

## 經驗與常見

1. **資料格式**：CSV 預先存在 Google Sheets，格式為 `標題,平台,時間,人氣,聯動,連結1,連結2,...`
   - 預設第一行為標題欄位，後面行為資料
   - 若第一欄包含「標題」則 `headerRows = 2`，否則 `headerRows = 1`

2. **緩存機制**：`loadCache()` 讀取 localStorage，`saveCache()` 儲存。若緩存超時 (> 3 分鐘) 自動移除。

3. **無網路模式**：當 `node_modules` 缺失或網路無法連結時，應該在 `node_modules` 目錄中尋找。

4. **檔案結構**：
   - `src/components/`：Vue SFC 組件
   - `src/composables/`：組合函式
   - `src/types.ts`：型別定義
   - `src/App.vue`：主畫面
   - `src/style.css`：Tailwind + Vue 過濾樣式

5. **CSS 樣式**：使用 Tailwind CSS (`@import "tailwindcss"`) + 自定義 `.card-enter-*/.card-leave-*` 過濾樣式

6. **TypeScript 配置**：`vue-tsc` 編譯用於檢查 TypeScript 文件，`vue-tsc -b` 進行快速編譯。

---

## 開發建議

1. **單一檔案原則**：所有組件和組合函式都放在單一檔案中
2. **型別安全**：所有 API 與 `Stream` 結構都使用 TypeScript 型別定義
3. **狀態管理**：不要使用 Vuex/Pinia，僅用 `ref`/`reactive`/`computed`
4. **過濾與搜尋**：注意 `filters.years` 包含的是 `string`，但 `Stream.streamedAt` 也是 `string`，故比較使用 `includes`
5. **無字串比對**：所有搜尋均使用 `toLowerCase().includes()` 進行不区分大小寫的模糊搜尋
6. **緩存**：不要改變 `CACHE_DURATION_MS` 除非有理由，儘早檢查 cache 是否存在
7. **依賴管理**：`package.json` 使用 `pnpm` 依賴管理

---

## 測試

本專案尚無明確的測試架構，請在開發時注意：
- 使用 `vue-tsc` 進行 TypeScript 編譯檢查
- 單元測試 (如需) 可使用 Vitest + Vue Test Utils

---

## 已知問題與注意事項

1. `parseCSV` 使用 `line.split(',')` 處理 CSV，若 CSV 中含有逗號 (逗號在 quoted 內的 CSV) 會有解析錯誤
2. `parseURL` 對 Twitch 連結的解析目前只支援 `twitch.tv/videos/\d+` 格式
3. `useStreamData` 的 `cached` 變數在 `fetchAndParse` 中未加正確的 `catch` 處理
4. 當 `node_modules` 不存在 (如 git checkout 後) 或 `dist` 目錄被刪除，組裝可能失敗
