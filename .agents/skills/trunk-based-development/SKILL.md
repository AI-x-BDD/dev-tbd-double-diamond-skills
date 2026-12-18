---
name: trunk-based-development
description: 以主幹式開發（Trunk Based Development）的原則做 git 分支、整合與發布決策。只要使用者要開發新功能、開分支、合併、rebase、推送、發布、討論 branching 策略（GitFlow／long-lived branch／feature branch）、feature flag、branch by abstraction、或希望「小步整合、主幹隨時可發布」，即使沒明說 TBD 也要使用。開發功能時，在動手改程式碼之前就應啟用，因為它決定分支與整合方式。Use for any branching, merging, integration or release decision, feature flags, and keeping main always releasable.
---

# trunk-based-development（主幹式開發）

官方定義（逐字）：「A source-control branching model, where developers collaborate on code in a single branch called ’trunk’」，並「resist any pressure to create other long-lived development branches」。

核心：所有人把**小而頻繁**的變更整合進同一條主幹（trunk，Git 慣稱 `main`），不留長命分支，讓主幹隨時可執行、可發布。目的是避免 merge hell 與壞建置。逐字原文摘錄見 `references/official-quotes.md`，整理後的規則與數字見 `references/research.md`。

關鍵官方原文：
- 「all team members commit to trunk at least once every 24 hours」
- 短命分支：「the branch should only last a couple of days.」、「the developer count should stay at one (or two if pair-programming).」
- 直接提交：「They run the full build after bringing their checkout up to date and commit/push if green.」
- Branch by abstraction 守則 2：「No commit pushed to the shared repository should jeopardize the ability to go live.」

## 開工前先看現況

1. `git status`、`git branch -a`、`git log --oneline -10`：確認目前分支、是否乾淨、主幹名稱（`main` 或 `master`）。
2. 確認如何跑測試與建置（看 README、package.json、Makefile 等）。找不到就問使用者，不要猜。
3. 若尚未是 git repo，先向使用者確認再 `git init`。

## 選整合方式

依團隊與情境選一種（來源 `/styles/`）：

| 情境 | 做法 |
|---|---|
| 單人或極小團隊（網站建議非 agent 團隊約 16 人以下可直接提交 trunk） | 本機建置通過後直接提交主幹 |
| 需要審查、或團隊較大 | 短命 feature branch + PR，存活約一到兩天 |
| 單人專案但使用者希望有分支紀錄 | 短命分支，完成後立即合併、刪除 |

使用者或專案另有規定（受保護的 main、必須走 PR）時照規定，並仍維持分支短命。

## 每個功能的循環

1. **同步**：從最新的主幹開始（`git pull`／`fetch`）。
2. **切小**：把需求切到「幾小時內可完成並整合」的大小。若切不小，改用下面的 flag 或 branch by abstraction，不要開長命分支。
3. **開短命分支（若採分支做法）**：從主幹開出，名稱帶意圖，例如 `feat/coupon-field`。同時只維持一條進行中的分支。
4. **小步提交**：每個 commit 都應讓建置保持綠燈、可獨立上線。提交訊息交給 git-conventional-commit（若已啟用）。
5. **整合前先跑測試**：在本機跑完整建置與測試（同 CI 那一套）。紅燈就先修，不推送。這是 TBD 的前提：「推上去看 CI 結果」會拖慢所有人。
6. **追上主幹**：整合前把主幹最新內容併入或 rebase 進來，再跑一次測試。
7. **整合並清理**：合併回主幹，刪除分支，確認主幹仍能執行。
8. **主幹壞了就先 revert**，再修，不要讓紅燈留著。

## 變更太大時

**Feature flag**（來源 `/feature-flags/`）：未完成的功能先上線但關閉。
- 以功能能力命名旗標；在最早的可控點（啟動或組態載入）讀旗標，把選擇集中在一處，避免到處 if/else。
- 測試有意義的旗標組合；旗標用完要移除，建議發布後約一個月內審查刪除。

**Branch by abstraction**（來源 `/branch-by-abstraction/`）：要替換既有實作且超過一兩個 commit 時：
1. 在舊實作外包一層抽象並提交。
2. 在抽象後寫新實作，預設關閉，提交。
3. 切換到新實作，提交。
4. 移除舊實作，（可選）移除抽象。
過程中每個 commit 都不得弄壞建置。需長期支援舊 API 或舊版本時不適用。

## 發布

- 發布頻率高：直接從主幹（或 tag）發布，bug 修在主幹向前滾動。
- 月度或更低頻、需要修補舊版：發布前數天才從主幹切發布分支，只接 cherry-pick；先修在主幹再 cherry-pick 過去，發布分支不合併回主幹。
- 不要為了發布凍結程式碼（code freeze）；未完成的工作用 flag 擋住。

## 避免的事

- 長命分支、同時開多條分支各自偏離主幹。
- 中途把半成品合併到主幹（除非該 commit 本身可上線）。
- 合併進別人的分支或發布分支。
- 推送前不跑測試、忽略不穩定測試。
- 旗標用完不清。

## 完成後回報（與其他開發 skills 併用時）

用簡短幾行說明：使用的整合方式與分支名稱、測試與建置結果（指令與通過／失敗）、主幹目前狀態（是否綠燈、可發布）、是否用了 flag 或 branch by abstraction、分支是否已刪除。若沒有跑測試要明講原因，不要含糊帶過。

## 來源

- https://trunkbaseddevelopment.com/ 及其子頁（short-lived-feature-branches、feature-flags、branch-by-abstraction、continuous-integration、continuous-review、release-from-trunk、branch-for-release、committing-straight-to-the-trunk、styles、fast-green-builds、deciding-factors、observed-habits）

完整規則、數字表、前提條件與反模式見 `references/research.md`。注意其中標示的未核對項目（`/alternative-branching-models/` 未讀；`/game-changers/` 後段為摘要）。
