# git commits 紀錄

專案：`expense-tracker`（路徑：`CH1-道館/1-1/expense-tracker/`，分支 `main`）
此檔是快照；原始紀錄以 `git log` 為準。

## 功能 1：新增一筆收支

需求：輸入金額、選收入或支出、選類別、選日期、寫備註，按下儲存後資料存起來，重新整理不會消失。

```
789edee | 2026-12-18 09:37 | chore: scaffold project with node test runner
6ea5bcf | 2026-12-18 09:37 | fix: let node discover tests instead of passing a directory
fe2469a | 2026-12-18 09:37 | feat(store): validate and persist transactions in localStorage
60d79d1 | 2026-12-18 09:38 | feat(ui): add form to record an income or expense
```

### 每筆變更

| commit | 異動檔案 | 說明 |
|---|---|---|
| `789edee` chore: scaffold project with node test runner | `.gitignore`、`package.json`（+11） | 專案骨架 |
| `6ea5bcf` fix: let node discover tests instead of passing a directory | `package.json`（+1 −1） | 修正骨架中 `npm test` 的錯誤指令（Node 24 把 `test/` 當模組） |
| `fe2469a` feat(store): validate and persist transactions in localStorage | `store.js`（+108）、`test/store.test.js`（+135） | 驗證與 localStorage 持久化，含損毀內容與寫入失敗的容錯；16 個測試 |
| `60d79d1` feat(ui): add form to record an income or expense | `index.html`（+72）、`app.js`（+103） | 表單、欄位錯誤顯示、已存紀錄列表 |

### 驗證狀態
- `npm test`：16 個測試全過（`store.js`）。
- 表單畫面（`index.html`、`app.js`）：僅語法檢查，尚未在瀏覽器實測。

## 功能 2：收支列表

需求：把所有紀錄依日期由新到舊列出，每筆顯示日期、類別、金額、備註，收入和支出要用顏色區分。

```
d3fc401 | 2026-12-18 | feat(list): sort transactions by date and build display rows
2fe1fc5 | 2026-12-18 | feat(ui): show transactions as a dated list with color per type
```

| commit | 異動檔案 | 說明 |
|---|---|---|
| `d3fc401` feat(list): sort transactions by date and build display rows | `list.js`、`test/list.test.js` | 排序（日期新到舊，同日依新增時間）、金額千分位、整理每列顯示資料；13 個測試 |
| `2fe1fc5` feat(ui): show transactions as a dated list with color per type | `app.js`、`index.html` | 日期／類別／金額／備註分欄、收入綠支出紅加 +/- 符號、空狀態 |

驗證狀態：`npm test` 29 個全過；畫面用假 DOM 在 Node 煙霧測試通過，未在真實瀏覽器實測。

## 功能 3：編輯和刪除

需求：列表上每筆紀錄都可以點進去修改內容，也可以刪除；刪除前要先跳出確認，避免誤刪。

```
06a9e27 | test(app): cover app.js behavior with a minimal fake DOM
b6e6f31 | feat(store): update and remove transactions by id
6cef21c | feat(ui): edit and delete transactions from the list
```

| commit | 異動檔案 | 說明 |
|---|---|---|
| `06a9e27` test(app): cover app.js behavior with a minimal fake DOM | `test-support/fake-dom.js`、`test/app.test.js` | 先補上 `app.js` 的自動化測試工具，覆蓋功能 1、2 的行為；8 個測試 |
| `b6e6f31` feat(store): update and remove transactions by id | `store.js`、`test/store.test.js` | `update`（同樣驗證、保留 id 與建立時間）與 `remove`；10 個測試 |
| `6cef21c` feat(ui): edit and delete transactions from the list | `app.js`、`index.html`、`test/app.test.js` | 編輯／刪除按鈕、編輯模式、刪除前 `confirm()`；15 個測試 |

驗證狀態：`npm test` 62 個全過；畫面以假 DOM 自動化測試，未在真實瀏覽器實測。

## 功能 4：月結統計

需求：顯示目前所選月份的總收入、總支出和結餘，數字要跟著新增、編輯、刪除、篩選即時更新。
範圍決定（經詢問）：一起做月份選擇器（同時篩選列表與統計），只有單一月份，沒有「全部」。

```
74c85f3 | test(app): pin the clock in the fake DOM
c927592 | feat(list): filter by month and summarize income, expense and balance
042c615 | feat(ui): add month picker and monthly income, expense and balance
```

| commit | 異動檔案 | 說明 |
|---|---|---|
| `74c85f3` test(app): pin the clock in the fake DOM | `test-support/fake-dom.js`、`test/app.test.js` | 固定測試時鐘，讓「預設月份／預設日期」不隨真實日期變動 |
| `c927592` feat(list): filter by month and summarize income, expense and balance | `list.js`、`test/list.test.js` | `filterByMonth`、`summarize`（以分為單位避免浮點誤差）、`toSummary`；11 個測試 |
| `042c615` feat(ui): add month picker and monthly income, expense and balance | `app.js`、`index.html`、`test-support/fake-dom.js`、`test/app.test.js` | 月份選擇器、三個統計數字、跨月儲存提示；13 個新測試，另修改 1 個既有測試 |

驗證狀態：`npm test` 87 個全過；畫面以假 DOM 自動化測試，未在真實瀏覽器實測。

## 功能 5：匯出 CSV

需求：把目前列表上的紀錄（套用篩選後的結果）匯出成 CSV 檔下載，欄位包含日期、收入或支出、類別、金額、備註，用 Excel 打開中文不能變亂碼。

```
258e052 | feat(csv): build an Excel-safe CSV from transactions
7b5d52c | feat(ui): export the shown month as a CSV download
```

| commit | 異動檔案 | 說明 |
|---|---|---|
| `258e052` feat(csv): build an Excel-safe CSV from transactions | `csv.js`、`test/csv.test.js` | UTF-8 BOM、CRLF、跳脫逗號／引號／換行、中和開頭為 `= + - @ Tab CR` 的文字；18 個測試 |
| `7b5d52c` feat(ui): export the shown month as a CSV download | `app.js`、`index.html`、`test-support/fake-dom.js`、`test/app.test.js` | 匯出按鈕、以月份命名的下載檔、空月份提示；13 個新測試 |

驗證狀態：`npm test` 118 個全過；另以實際程式碼產出檔案並檢查位元組（開頭 `ef bb bf`）。未在 Excel 或真實瀏覽器實測。

## 之後的功能
（功能 6 起依序補在這裡；題目要求 5~8 個功能，目前已達下限）

## 重新產生此紀錄
```bash
cd CH1-道館/1-1/expense-tracker
git log --format='%h | %ad | %s' --date=format:'%Y-%m-%d %H:%M' --reverse
```
