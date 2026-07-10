# 複習練習清單

依序做完，可以快速找回 Vue 3 手感。每一項都可以直接叫 Claude Code 幫你或跟你一起做。

## 1. 暖身：跑起來
1. `npm install`
2. `npm run dev`，打開瀏覽器看預設頁面
3. 打開 `src/App.vue`，改一行文字，存檔看熱重載

## 2. Composition API 複習
- 打開 `src/components/HelloWorld.vue`
- 加一個按鈕，用 `ref()` 做一個計數器（count++）
- 用 `computed()` 算出「是否為偶數」並顯示

## 3. Props / Emit
- 新增一個 `src/components/TodoItem.vue`
- 接收 `text: string`、`done: boolean` 作為 props
- 點擊時 emit 一個 `toggle` 事件給父層

## 4. 表單與雙向綁定
- 新增一個 `src/components/TodoInput.vue`
- 用 `v-model` 綁定輸入框
- 按 Enter 或按鈕時 emit 新增事件，並清空輸入框

## 5. 狀態管理（Pinia）
- 在 `src/stores/` 建立 `todos.ts` store
- 存放 todo 陣列，提供 `addTodo` / `toggleTodo` actions
- 在頁面中用 `useTodosStore()` 串接上面做的元件，做出一個簡單待辦清單

## 6. 路由
- 在 `src/views/` 新增一個 `TodosView.vue`
- 在 `src/router/index.ts` 加一條路由 `/todos`
- 在導覽列加連結

## 7. 測試
- 在 `src/components/__tests__/` 幫 `TodoItem.vue` 寫一個測試
- 驗證 emit 是否正確觸發

## 建議跟 Claude Code 的互動方式
- 卡住時直接描述問題並貼錯誤訊息，例如：「這個 v-model 沒有更新畫面，為什麼？」
- 寫完一個練習後可以問：「幫我 review 這段程式碼，有沒有更符合 Vue 3 慣例的寫法？」
- 想加深印象可以要求：「先不要給我答案，一步步引導我自己寫出來」
