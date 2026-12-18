---
name: git-conventional-commit
description: 依 Conventional Commits 1.0.0 撰寫、檢查、拆分 git commit 訊息。只要使用者要 commit、提交、寫 commit message、整理或拆分變更、改寫歷史訊息、標示破壞性變更（breaking change）、或提到 feat/fix/chore/SemVer/changelog，即使沒明說「Conventional Commits」也要使用。開發功能的流程中，每一次要執行 git commit 前都應啟用。Use for any git commit, commit message review, splitting unrelated changes, or marking breaking changes.
---

# git-conventional-commit（慣例式提交）

讓每一筆 commit 都是「人讀得懂、機器讀得懂」的紀錄：type 說明變更性質，並直接對應 SemVer 版號與 CHANGELOG。依據 Conventional Commits 1.0.0，來源與完整規則見 `references/research.md`。

## 訊息格式

```
<type>[optional scope][!]: <description>

[optional body]

[optional footer(s)]
```

- type 與冒號加空格必填；scope、`!`、body、footer 選填。
- description 緊接在 `: ` 之後，是簡短摘要。Conventional Commits 規格本身沒有規定語氣與長度；採用 Angular 慣例（規格所承襲）：祈使現在式（"change" 不是 "changed"）、首字母不大寫、結尾不加句點、每行不超過 100 字元。專案另有規範時以專案為準。
- body 與 description 之間空一行，說明「為什麼改」而不是「改了哪幾行」。
- footer 與 body 之間空一行，格式為 `Token: value` 或 `Token #value`，token 內空白以 `-` 取代（如 `Reviewed-by`、`Refs`）。

## 流程

1. **看變更**：先 `git status`、`git diff`（含 staged），弄清楚這次實際改了什麼，不要憑對話記憶寫訊息。
2. **判斷是否該拆**：一筆 commit 只放一種意圖。若同時有新功能、無關的修 bug、格式整理、文件更新，就分開 `git add`（必要時用 `git add -p`）成多筆 commit。原因：規格 FAQ 建議一筆符合多個 type 時拆成多筆，拆開後 changelog 與 revert 才乾淨。
3. **選 type**：見下表。
4. **選 scope（可選）**：用一個名詞指出程式碼區塊（如 `auth`、`parser`）。專案已有慣用 scope 就沿用；沒有就省略，不要硬湊。
5. **判斷是否破壞相容**：對外介面、行為、資料格式的變更若會讓既有使用者壞掉，加 `!`，並建議加 `BREAKING CHANGE: <說明>` footer 寫清楚影響與遷移方式。
6. **寫訊息並 commit**，提交後用 `git log -1` 確認。

## type 選擇

| type | 何時用 | SemVer |
|---|---|---|
| `feat` | 新增功能（規格要求必須用） | MINOR |
| `fix` | 修 bug（規格要求必須用） | PATCH |
| `build` | Changes that affect the build system or external dependencies | 無隱含影響 |
| `ci` | Changes to our CI configuration files and scripts | 同上 |
| `docs` | Documentation only changes | 同上 |
| `perf` | A code change that improves performance | 同上 |
| `refactor` | A code change that neither fixes a bug nor adds a feature | 同上 |
| `style` | Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc) | 同上 |
| `test` | Adding missing tests or correcting existing tests | 同上 |
| `chore` | 規格頁建議的 type，但 Conventional Commits 與 Angular 皆未給定義；用於不屬於以上的雜項，並在專案有慣例時從其慣例 | 同上 |
| `revert` | 還原先前 commit，footer 用 `Refs: <sha>` 指出被還原者 | 規格未指定 |

上面七個定義為 Angular 的逐字原文（見 `references/official-quotes.md`）；規格頁本身只建議這些 type，不定義含義。

任何 type 只要帶 breaking change（`!` 或 footer）就對應 MAJOR。

## 破壞性變更寫法

```
feat(api)!: remove v1 token endpoint

BREAKING CHANGE: clients must migrate to /v2/token before upgrading.
```

- `BREAKING CHANGE` 必須大寫；`BREAKING-CHANGE` 視為同義。
- 只用 `!` 時可省略 footer，但此時 description 必須描述破壞性變更。

## 規則提醒

- 規格不區分大小寫（`BREAKING CHANGE` 除外），但專案內要一致。團隊慣例通常用小寫。
- type 用錯：尚未合併或發布前用 `git rebase -i` 修訂；已推送到共享分支時，改寫歷史前先確認團隊同意，否則另開一筆更正。
- 非規格 type（如手誤 `feet`）不會被拒絕，但依規格運作的工具會漏掉它，所以務必檢查拼字。
- 專案處於 0.y.z 初期開發也不例外，照常使用。
- 不要使用 `--no-verify` 跳過 hook；若 commit-msg hook（如 commitlint）擋下，修訊息而不是繞過。
- 尊重專案現有規範：若 repo 已有 commitlint 設定或 CONTRIBUTING 指定 type／scope 清單，以它為準。

## 範例

```
feat(cart): add coupon code field to checkout
```
```
fix: prevent racing of requests

Introduce a request id and a reference to latest request. Dismiss
incoming responses other than from latest request.

Refs: #123
```
```
refactor(parser): extract token reader into its own module
```
```
revert: let us never again speak of the noodle incident

Refs: 676104e, a215868
```

## 完成後回報（與其他開發 skills 併用時）

用一兩行說明：實際使用的 commit message（逐字）、為何選該 type、是否有拆成多筆、有無 breaking change。

## 來源

- https://www.conventionalcommits.org/en/v1.0.0/ （規格、FAQ）
- https://www.conventionalcommits.org/en/about/ （緣起、工具）
- https://semver.org/ （版號規則）

規格 16 條逐條整理、FAQ 與未能核對的項目見 `references/research.md`。
