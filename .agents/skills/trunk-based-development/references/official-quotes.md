# 官方原文摘錄：Trunk Based Development

說明：trunkbaseddevelopment.com 只能取得 125 字元內的短句，下列引號內為逐字原文，其餘為意譯並已標明。

## 定義與 CI
來源：https://trunkbaseddevelopment.com/
- 定義：「A source-control branching model, where developers collaborate on code in a single branch called ’trunk’」，接著說要用有文件記載的技術，「resist any pressure to create other long-lived development branches」。
- CI：「all team members commit to trunk at least once every 24 hours」（出現在首頁的 Elaboration 段，不在 /continuous-integration/ 頁）。

來源：https://trunkbaseddevelopment.com/continuous-integration/
- 「Every development team bigger than three people needs a CI daemon.」
- CI 的目的是驗證單一整合點，「And do it daily if not more.」

## 短命 feature branch
來源：https://trunkbaseddevelopment.com/short-lived-feature-branches/
- 「the branch should only last a couple of days.」
- 「Any longer than two days, and there is a risk of the branch becoming a long-lived feature branch.」
- 「the developer count should stay at one (or two if pair-programming).」
- 「Merges to the short-lived feature branch are allowed to bring it closer to HEAD of main (trunk).」
- 「Merges to main (trunk) are allowed only as part of closing out the short-lived feature branch.」
- 「Breaking the contract」清單（引文）：「intermediate merges to main (trunk) - at least where the commit was not able to go live on its own」、「merges (intermediate or not) to other people’s short-lived feature branches」。清單另禁止（意譯）：合併到發布分支、開發者工作站 clone 之間直接合併、除 pair 夥伴外的人加入該分支。

## 直接提交 trunk
來源：https://trunkbaseddevelopment.com/committing-straight-to-the-trunk/
- 「They run the full build after bringing their checkout up to date and commit/push if green.」
- 風險緩解：「only pushing to trunk if that passes.」；頁面稱推送前跑完整建置是「an essential integration activity」。
- 頁面沒有編號步驟；Agent 區段的迴圈（意譯）：與 HEAD 同步、做小變更、本機建置測試、再同步、推送；被拒就 rebase 重試。

## Branch by abstraction
來源：https://trunkbaseddevelopment.com/branch-by-abstraction/
- 「Branch by Abstraction is a set-piece technique to effect a ’longer to complete’ change in the trunk.」
- 規則 1：對已依賴被改程式碼的開發者，「we do not want them to be slowed down in any way.」
- 規則 2：「No commit pushed to the shared repository should jeopardize the ability to go live.」
- 步驟（意譯）：1) 在要替換的程式碼外包抽象並提交，過程不得弄壞建置；2) 寫第二個實作，保持關閉；3) 對團隊打開開關並提交推送；4) 移除舊實作；5) 移除抽象。

## Feature flag
來源：https://trunkbaseddevelopment.com/feature-flags/
- 「Feature Flags are a time-honored way to control the capabilities of an application or service in a large decisive way.」
- 「If you at all can, you want to avoid if/else conditions in the code where a path choice would be made.」
- 「It is important to have CI guard your reasonable expected permutations of flags.」
- 「Flags get put into codebases over time and often get forgotten.」建議（意譯）：把旗標列進 README 並標「review for delete」日期。
