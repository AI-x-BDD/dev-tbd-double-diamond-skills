# dev-tbd-double-diamond-skills

## 關於這個 repo

我在這個 repo 整理了三支「開發流程」skills：開發前用雙鑽石想清楚、整合時用主幹式開發維持主幹可發布、提交時用慣例式提交寫出可讀的歷史。三支各自可以單獨啟用，也設計成每次開發新功能時依序一起用。

每支 skill 都附 `references/`：`official-quotes.md` 是官方原文摘錄，`research.md` 是我整理的研究筆記與來源連結，方便回到原始內容核對。

## 結構說明

| 路徑 | 內容 |
|---|---|
| `.claude/skills/` | Claude Code 格式的 skills |
| `.agents/skills/` | Codex／.agents 格式的 skills（與 `.claude/skills/` 內容一致） |
| `VERSION` | template 版本 |

> 以上路徑是《AI x BDD》課程平台抓取與展示 skills 的固定位置，請勿更名、搬移或刪除。

## 道館作業

本 repo 用於繳交 **CH1 道館 1-1：立刻組合三支很有幫助的 Skills（git／TBD／雙菱形流程）**：

1. 我依道館頁的題目，研究 Conventional Commits 1.0.0、Trunk Based Development、Design Council Double Diamond 三個主題，並用 `/skill-creator` 整理成三支 skills。
2. 我用一個小型記帳 Web App（`expense-tracker`，純 HTML／JS，資料存 localStorage）實際開發了 5 個功能，每個功能前依序啟用三支 skills。
3. 我錄製了一支 demo 影片，呈現三支 skills 如何一起使用，以及我觀察到的結果與優化空間。
4. 我在課程平台的道館頁貼上本 repo 連結與影片連結。

## Skills 與設計想法

### `double-diamond-principle`

- **用途**：依 Design Council 的 Double Diamond（探索、定義、發展、交付），在動手寫程式前先理解問題、收斂範圍、比較做法並小範圍驗證。
- **使用時機**：要開發新功能或專案、需求模糊、想「先想清楚再做」、要在多個方案間取捨時。
- **設計想法**：AI 拿到需求常直接開寫。我把「先問會改變做法的問題、寫出範圍與驗收條件、至少比較兩種做法」寫成固定步驟，並規定取得新資訊要回頭修正前面的判斷。
- **驗證狀態**：已在 `expense-tracker` 的 5 個功能中實際使用。實測發現「小範圍驗證」常只靠推論、沒有真的做原型，這是優化空間。

### `trunk-based-development`

- **用途**：以主幹式開發原則做分支、整合與發布決策：小步提交、整合前先跑測試、主幹隨時可執行，未完成的長變更用 feature flag 或 branch by abstraction。
- **使用時機**：開新功能、開分支、合併、推送、發布，或討論 branching 策略時。
- **設計想法**：單人小專案也需要明確規則，否則 AI 容易留下大而久的分支。我讓 skill 先判斷「直接進主幹」還是「短命分支」，並要求回報整合狀態。
- **驗證狀態**：已實際使用，但專案沒有遠端，只驗證到本機 `main` 的小步提交與提交前跑測試；feature flag 與 branch by abstraction 沒有用到，**未驗證**。

### `git-conventional-commit`

- **用途**：依 Conventional Commits 1.0.0 撰寫、檢查、拆分 commit message，並標示破壞性變更。
- **使用時機**：每次要執行 `git commit` 前，或要整理、拆分變更、改寫歷史訊息時。
- **設計想法**：把「不同意圖拆開提交、type 與簡短描述要對」變成提交前的檢查，而不是事後補救。
- **驗證狀態**：已實際使用，`expense-tracker` 的 commits 格式皆符合；破壞性變更標示沒有遇到情境，**未驗證**。

## 已知限制：缺少「先畫靶、再射箭」

這三支 skills 目前都沒有「先畫靶、再射箭」的概念，也就是**先把驗收標準寫成可執行的測試，再動手實作**。

- 現況：雙鑽石只要求寫出範圍與驗收條件，那些條件沒有被轉成測試。TBD 只要求整合前「跑」測試。慣例式提交只有 `test` 這個 type。測試永遠排在實作之後。
- 風險：實作完才決定怎樣算對，等於射完箭再畫靶，怎麼射都會中，驗收也就沒有意義。
- 優化方向：在雙鑽石收斂出驗收條件之後、進入 TBD 的整合之前，加一步「先把驗收條件寫成測試（TDD／BDD 情境），看它紅燈，再實作到綠燈」。可以放進雙鑽石的 Deliver 步驟，或另做一支測試先行的 skill。
- 驗證狀態：**未驗證**，目前只是已識別的缺口，三支 skills 都還沒有這個步驟。

## 實際成果

三支 skills 搭配開發的 `expense-tracker` 功能與 commits 紀錄見 `docs/expense-tracker-git-log.md`。

## 交流

這些 skills 歡迎直接取用，或依你的專案調整。如果有使用上的問題或改進建議，歡迎開 issue 與我討論。

---

## 官方宣告（以下區塊請保留）

本 repo 為[水球軟體學院](https://world.waterballsa.tw)《AI x BDD：規格驅動全自動化開發術》課程的學員產出，用於公告課程中道館作業的展示，並依[官方 Template](https://github.com/AI-x-BDD/aixbdd-skill-homework-template) 建立。

《AI x BDD：規格驅動全自動化開發術》課程四大特色：

1. **【軟工方法論＋結果導向】**
   只談 AI coding 不談軟工方法論，是不學無術！課程中強調結果導向的開發方法：只要訂好驗收標準，就可以 One-Shot 開發到位！
2. **【最完整的 SDD 概念與實作】**
   市面上最完整的 SDD 課程，一次教你 Skills、SDD、TDD、BDD 的知識與實踐，輕鬆實踐高效可靠全自動開發。
3. **【企業級實戰導入】**
   用企業級實踐導入高規格，不只學會工具，更知道如何舉一反三完全客製化企業專案需求。
4. **【課程教學方式與物超所值】**
   這是一堂理論、實務跟實戰三者兼具的 SDD 線上課程，用工作坊級別的學習體驗，不是只是教概念，而是直接帶著做！

[了解更多課程內容說明](https://waterballs.tw/Ghl6O)

## 開源專案：AI x BDD

水球老師把這套 AI x BDD 的方法論做成開源 pipeline skill：把產品迭代寫成 Gherkin，再一路帶到 RED → GREEN → REFACTOR。

覺得有幫助，歡迎給它一顆 Star：

[![Star Waterball-Software-Academy/aixbdd](https://img.shields.io/github/stars/Waterball-Software-Academy/aixbdd?style=social)](https://github.com/Waterball-Software-Academy/aixbdd)

## 相關問題洽詢管道

1. [水球軟體學院 LINE 官方帳號](https://lin.ee/STIsOLZ)
2. 客服信箱：[support@waterballsa.tw](mailto:support@waterballsa.tw)
3. [水球軟體學院（社群）Discord](https://discord.gg/Ymjz7NmZXn)

---

© 2026 水球球特務有限公司版權所有，侵害必究。
