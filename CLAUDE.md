# Vue 練習專案

這是一個給久未寫程式的前端工程師複習用的 Vue 3 專案，使用官方 `create-vue` 建立。

## 技術棧
- Vue 3 (Composition API + `<script setup>`)
- TypeScript
- Vue Router
- Pinia（狀態管理）
- Vite
- ESLint + Prettier
- Vitest（單元測試）

## 常用指令
- `npm install` — 安裝依賴（第一次使用前必須先跑）
- `npm run dev` — 啟動開發伺服器（預設 http://localhost:5173）
- `npm run build` — 打包正式版
- `npm run test:unit` — 跑單元測試
- `npm run lint` — 檢查程式碼風格
- `npm run format` — 自動格式化

## 專案結構
- `src/components/` — 元件
- `src/views/` — 頁面（由 router 導入）
- `src/router/` — 路由設定
- `src/stores/` — Pinia store
- `src/components/__tests__/` — 元件測試

## 給 Claude 的提示
如果使用者請你幫忙加功能、修 bug 或寫測試，請優先使用 Composition API +
`<script setup lang="ts">` 風格，符合此專案既有慣例。
