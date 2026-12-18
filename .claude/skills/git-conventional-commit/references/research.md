# 研究：Conventional Commits 1.0.0（慣例式提交）

## 來源
- 主規格：https://www.conventionalcommits.org/en/v1.0.0/（Summary、Specification、Examples、FAQ）
- 緣起與工具：https://www.conventionalcommits.org/en/about/
- SemVer：https://semver.org/（#summary、#faq）
- 未讀：Contributing（GitHub repo https://github.com/conventional-commits/conventionalcommits.org，站外）
- 注意：規格頁沒有獨立的 Specification／FAQ 網址，皆為同頁錨點。

## 關鍵字
| 詞 | 意義 |
|---|---|
| type | 名詞，必填，如 `feat`、`fix` |
| scope | 選填，括號內的名詞，指程式碼的某個區塊，如 `feat(parser):` |
| `!` | 選填，放在冒號前，標示破壞相容 |
| description | 必填，冒號空格後的簡短摘要 |
| body | 選填，與 description 間空一行，自由格式、可多段 |
| footer | 選填，與 body 間空一行，格式仿 git trailer |
| BREAKING CHANGE | footer token，必須大寫；`BREAKING-CHANGE` 為同義詞 |
| SemVer | MAJOR.MINOR.PATCH 版號 |

## 訊息結構
```
<type>[optional scope][!]: <description>

[optional body]

[optional footer(s)]
```

## 執行步驟（由規則推導）
1. 選 type：新功能 `feat`、修 bug `fix`，其他 type 允許（見下表）。
2. 選填 scope，用括號包住名詞。
3. 若破壞相容：在冒號前加 `!`，或加 `BREAKING CHANGE:` footer（可兩者並用）。
4. 寫 `: `（冒號加空格，必填）。
5. 寫簡短 description。
6. 需要時空一行寫 body。
7. 需要時空一行寫 footer（`Token: value` 或 `Token #value`，token 內空白以 `-` 取代）。

範例：
```
fix: prevent racing of requests

Introduce a request id and a reference to latest request. Dismiss
incoming responses other than from latest request.

Reviewed-by: Z
Refs: #123
```

## 規格 16 條（保留 MUST/SHOULD 強度）
| # | 內容 | 強度 |
|---|---|---|
| 1 | commit 必須以 type 開頭，後接選填 scope、選填 `!`、必填冒號與空格 | MUST |
| 2 | 新增功能必須用 `feat` | MUST |
| 3 | 修 bug 必須用 `fix` | MUST |
| 4 | scope 可加在 type 後；必須是括號內描述程式碼區塊的名詞 | MAY / MUST |
| 5 | description 必須緊接在冒號空格後，是程式碼變更的簡短摘要 | MUST |
| 6 | body 可有；必須在 description 後空一行 | MAY / MUST |
| 7 | body 為自由格式，可多段 | MAY |
| 8 | footer 可有，在 body 後空一行；每個 footer 必須是 token + `:<space>` 或 `<space>#` + value | MAY / MUST |
| 9 | footer token 必須以 `-` 取代空白（如 `Acked-by`）；`BREAKING CHANGE` 為例外 | MUST |
| 10 | footer value 可含空白與換行；遇到下一個合法 token＋分隔符時必須結束解析 | MAY / MUST |
| 11 | 破壞性變更必須標示於 type/scope 前綴或 footer | MUST |
| 12 | footer 形式必須是大寫 `BREAKING CHANGE: 說明` | MUST |
| 13 | 前綴形式必須在冒號前加 `!`；用了 `!` 可省略 footer，此時 description 須描述破壞性變更 | MUST / MAY / SHALL |
| 14 | 可使用 `feat`、`fix` 以外的 type | MAY |
| 15 | 實作不得區分大小寫，唯 `BREAKING CHANGE` 必須大寫 | MUST NOT / MUST |
| 16 | footer token 的 `BREAKING-CHANGE` 必須視同 `BREAKING CHANGE` | MUST |

## Type 清單
| type | 來源／意義 | SemVer |
|---|---|---|
| `feat` | 規格（規則 2） | MINOR |
| `fix` | 規格（規則 3） | PATCH |
| `build` `chore` `ci` `docs` `style` `refactor` `perf` `test` | 規格頁稱為 `@commitlint/config-conventional`（基於 Angular 慣例）所建議；規格頁沒有定義各自含義 | 無隱含影響 |
| `revert` | 不在規格 type 清單，FAQ 建議用於還原 | 頁面未指定 |
| 其他 | 規則 14 允許 | 無隱含影響（除非帶 BREAKING CHANGE） |

Angular 來源：https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines

## 破壞性變更
- footer：`BREAKING CHANGE: <說明>`
- 前綴：`feat!: ...` 或 `feat(api)!: ...`（可省略 footer）
- 可用在任何 type。
- 範例：`feat!: drop support for Node 6`，footer `BREAKING CHANGE: use JavaScript features not available in Node 6.`

## SemVer 對應
| commit | 版號 |
|---|---|
| `fix` | PATCH |
| `feat` | MINOR |
| 任何 type + BREAKING CHANGE | MAJOR |

SemVer 重點：須宣告 public API；已發布版本不得修改，只能發新版；0.y.z 為初期開發，任何事都可能變；新增向下相容功能或棄用功能須升 MINOR；不相容變更須升 MAJOR，且 MINOR、PATCH 歸零。

## Revert
規格不定義 revert 行為，交給工具作者。FAQ 建議：
```
revert: let us never again speak of the noodle incident

Refs: 676104e, a215868
```

## FAQ 摘要
- 初期開發：視同已發布，因為別人可能已依賴。
- 大小寫：皆可，但要一致。
- 一個 commit 符合多個 type：盡量拆成多個 commit。
- 會拖慢開發？規格主張它阻止雜亂的快速前進，長期有利。
- type 用錯（仍是合法 type，如 `fix` 寫成 `feat`）：合併或發布前用 `git rebase -i` 修；發布後視工具而定。
- type 用錯（非規格 type，如 `feet`）：不嚴重，只是依規格運作的工具會漏掉這筆。
- 所有貢獻者都要遵守？不必。採 squash 工作流時，維護者可在合併時修訊息。

## 適用條件、例外與注意
- 適用：想要明確 commit 歷史、機器可讀變更資訊的團隊。規格列的好處：自動產生 CHANGELOG、自動判斷版號、溝通變更性質、觸發建置與發布、讓人容易貢獻。
- 注意：
  - `feat`、`fix` 以外的 type 沒有隱含 SemVer 影響。
  - 非規格 type 不會被拒絕，只會被工具略過。
  - 規格沒有定義 revert 行為。
  - 初期開發（0.y.z）不例外。
- 工具（取自 about 頁，未逐一驗證）：commitlint、commitizen、semantic-release、git-cliff。
- 授權：CC BY 3.0。

## 待核對
- 各 type（`docs`、`style`、`refactor` 等）的精確定義，規格頁沒有寫，Skill 若要寫定義須標明出自 Angular 慣例。
