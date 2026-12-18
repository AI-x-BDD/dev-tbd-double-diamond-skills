# 研究：Trunk Based Development（主幹式開發）

## 來源（皆 HTTP 200）
- https://trunkbaseddevelopment.com/
- /short-lived-feature-branches/ 、/feature-flags/ 、/branch-by-abstraction/ 、/continuous-integration/ 、/continuous-review/
- /release-from-trunk/ 、/branch-for-release/ 、/committing-straight-to-the-trunk/ 、/game-changers/ 、/monorepos/ 、/expanding-contracting-monorepos/ 、/observed-habits/
- 補讀：/styles/ 、/fast-green-builds/ 、/deciding-factors/
- 不存在：`/trunk-based-development-vs-gitflow`、`/ci-and-trunk`。相近頁 `/alternative-branching-models/` 未讀。
- 注意：/game-changers/ 後段（Thierry de Pauw 條目起，含 merge queue、Jujutsu/Sapling、coding agents）是模型摘要，非逐字。

## 關鍵字
- **Trunk / main**：所有人整合進去的單一共用分支。
- **TBD**：開發者頻繁把小變更整合進 trunk，避免長命開發分支。
- **Short-lived feature branch**：存活約一到兩天、一位開發者（或一對）、經快速審查後合併。
- **Committing straight to trunk**：直接推 trunk，適合小團隊，推之前先跑本機建置。
- **CI**：網站定義的核心要求是每人至少每 24 小時提交到 trunk 一次；也指驗證用的建置伺服器。
- **Pre-integrate build**：推送前在本機跑完整建置（編譯、單元、整合測試）。
- **Continuous code review**：審查在數分鐘到數十分鐘內處理。
- **Feature flag**：開關程式路徑，可在建置、啟動或執行期設定。
- **Branch by Abstraction（BbA）**：用抽象層、第二個實作與開關替換實作，不開分支。
- **Branch for release**：發布前才從 trunk 切出發布分支，只 cherry-pick 修正。
- **Release from trunk**：直接從 trunk 或 tag 發布，修正向前滾動。
- **Merge Meister**：輪值負責 cherry-pick 的人。
- **Build Cop**：處理壞掉建置的人。
- **Chasing HEAD**：一天多次從 trunk 更新。
- **Monorepo**、**merge queue**、**Test Impact Analysis** 見 /monorepos/、/game-changers/。

## 方法論
- 單一共用分支；不另開長命開發分支。目標是避免 merge hell 與壞建置。
- 是 CI／CD 的關鍵推手：頻繁提交讓程式碼隨時可發布。
- 兩種做法：極小團隊直接提交 trunk；或用 pull request，但分支必須短命，且產生於單一開發者工作站（個人、pair、mob）。
- 較大的變更用 feature flag、branch by abstraction 與「不得弄壞建置」規則。
- 網站所稱 TBD 是「強制的單一共用分支」；其他分支模型也能做 CI，但不算 TBD。

## 執行步驟

### A. 直接提交 trunk（小團隊）
來源：/committing-straight-to-the-trunk/、/styles/
1. 與 trunk 同步。
2. 做一個小變更。
3. 本機跑完整建置（與 CI 同一套）。
4. 通過且為最新就 commit、push。
5. 若 push 被拒（別人先推），pull、重建、再推。
6. 若推後建置壞了，盡快 revert；三四人的極小團隊可立即修。

### B. 短命 feature branch
來源：/short-lived-feature-branches/、/continuous-review/
1. 從 trunk 開分支，一位開發者（或一對），約一到兩天。
2. 本機 commit，保持本機建置綠燈。
3. 視需要把 trunk 併入或 rebase 進分支。
4. 工作完成即開 PR；審查要優先處理，等審查的時間也算進分支壽命。
5. 最後一步才合併回 trunk，然後刪分支。
6. 允許的合併：trunk → 你的分支（多次）、你的分支 → trunk（結束時一次）。

### C. Branch by Abstraction
來源：/branch-by-abstraction/
適用：變更要花超過一兩個 commit（例：五天）且會干擾他人。守則：不能拖慢別人；推上去的 commit 不能危及上線。
1. 在要替換的程式碼外包一層抽象，commit（可多個 commit，皆不得弄壞建置）。
2. 在抽象後寫第二個實作，關閉狀態下 commit。
3. 對所有人打開開關，commit、push。
4. 移除舊實作。
5. （選用）移除抽象層。
- 優點：遷移可暫停與續做；放棄成本低（刪新實作即可）。
- 限制：需長期支援舊 API 或舊版本時不適用。
- 範例：ThoughtWorks Go CI server 以此把 iBatis 換成 Hibernate。

### D. Feature flag
來源：/feature-flags/
1. 以功能能力命名旗標（可為加法式，不限 A/B）。
2. 在替代實作前放抽象，讓選擇只發生在一處。
3. 在啟動最早的可控點讀旗標並綁定實作。
4. 粒度依情況，從整個元件到小設定。
5. CI 要測有意義的旗標組合（單元測試後依有意義的排列組合分流）。
- 類型：build flag、launch-time flag、runtime flag（須跨重啟保存、跨水平擴展節點一致）、A/B 與 beta。
- 陷阱：旗標用完沒移除。設「待刪除審查日」，建議發布後約一個月。

### E. 發布
來源：/release-from-trunk/、/branch-for-release/
- 從 trunk 發布：發布頻率極高時不用發布分支；版號常用 commit 序號或日期時間；bug 修在 trunk 並向前滾動。
- Branch for release：月度或更低頻、且需中間修補版時用。發布前數天才切分支；發布分支不接新開發；先在 trunk 修並附測試，再 cherry-pick 到發布分支；發布分支不合併回 trunk；結束後刪除（Git 先打 tag）。
- 未完成工作可放在線上關閉的 flag 後面，這樣能直接從 HEAD 切發布分支。
- 不要有 code freeze。

## 具體規則與數字
| 主題 | 規則／數字 | 來源 |
|---|---|---|
| 短命分支壽命 | 約兩天；超過兩天有變長命風險 | /short-lived-feature-branches/ |
| 故事大小 | 從開始到 push 以「小時」計；超過兩天會產生開分支的壓力 | /deciding-factors/ |
| 每分支人數 | 一人，pair 時兩人 | /short-lived-feature-branches/ |
| 同時分支數 | 每人同時只有一條短命分支 | /short-lived-feature-branches/ |
| CI 要求 | 每人至少每 24 小時提交 trunk 一次 | / |
| 同步頻率 | 一天多次追 HEAD | /observed-habits/ |
| 直接提交 trunk | 非 agent 團隊約 16 人以下 | /styles/、/committing-straight-to-the-trunk/ |
| 短命分支 | 約 16 人以上更有效率；適用 2 至 1000 位提交者 | /styles/ |
| CI 伺服器 | 超過三人的團隊需要 | /continuous-integration/ |
| 建置時間 | 快：約一分鐘；慢：十分鐘以上 | /committing-straight-to-the-trunk/ |
| 建置與提交頻率 | 10 秒建置配上每 5 分鐘一次提交很好；5 分鐘建置配上每 10 秒一次提交是地獄 | /styles/ |
| 審查時效 | 數分鐘最佳、數十分鐘可接受；超過一到兩小時傷害週期時間 | /continuous-review/ |
| VCS 同步時間 | 已是最新時 3 秒內；落後時不超過 15 秒 | /deciding-factors/ |
| Repo 大小 | 建議歷史約 1 GB 以內（Git/Mercurial，不含 Git-LFS） | /deciding-factors/ |
| 測試比例（引用 Google） | 70:20:10（small:medium:large） | /game-changers/ |
| 發布分支切出時機 | 發布前數天，just in time | /branch-for-release/ |
| Flag 清理 | 約發布後一個月審查刪除 | /feature-flags/ |

## 前提條件
來源：/fast-green-builds/、/committing-straight-to-the-trunk/、/observed-habits/、/continuous-review/、/styles/
- 快速、可靠、永遠綠燈的建置，本機與 CI 用同一套。
- 分層測試：大量快速單元測試，少量整合測試，推送前跑 smoke test；效能、浸泡、安全等非功能測試放後段。
- 超過約三人要有 CI 伺服器；事前驗證優於事後。
- 快速審查（分鐘級），或 pair／mob。
- 共同程式碼擁有權，拒絕變更要有客觀公開的規則。
- Shared-nothing 本機環境：整個應用與測試可在開發機執行。
- 薄的垂直切片與小故事，每個 commit 都可上線。
- 隨時可發布。
- 資料庫 migration 納入版控。
- 高提交率：merge queue、每個 commit 一次建置、自動 revert，必要時 TIA。
- 有 agent 的團隊：本機建置要快、測試不易被 agent 取巧、審查要跟得上。

## 反模式與例外
**破壞短命分支契約：**
- 中途合併到 trunk（除非該 commit 可獨立上線）。
- 合併到別人的短命分支。
- 合併到發布分支。
- 開發者 clone 之間直接合併。
- 除 pair 夥伴外的人加入你的分支。

**其他反模式：** 短命分支悄悄變長命；多個 worktree 各自偏離 trunk；在發布分支修 bug 卻忘了 cherry-pick 回 trunk；發布前 code freeze；靠 push 後 CI 才知道好壞；不穩的測試讓人學會忽略建置；提交前建置塞進非功能測試；旗標用完沒清；把「有 CI 伺服器」等同於 CI；審查積壓；monorepo 沒有有向圖建置系統。

**例外與注意：**
- BbA 不適合需長期支援舊 API 或舊版本的情況。
- 發布必須凍結一段固定期間時，發布分支才是對的工具。
- 企業治理若要求具名人類核准，PR 仍會保留。
- TIA 對窄而深的程式庫（如編譯器）用處較低。
- 網站對 agentic coding 的看法部分屬預測，所稱「第四種風格」尚未發布。

## 待核對
- /alternative-branching-models/（與 GitFlow 的比較）未讀。
- /game-changers/ 後段只有摘要。
- 「小於 16 人」與舊版「1 至 100 位提交者」兩種說法並存，Skill 引用時須標明是非 agent 團隊的新版指引。
