# 官方原文摘錄：Conventional Commits

說明：conventionalcommits.org 的原文只能取得短句，其餘為意譯並已標明。Angular 部分為開源內容，逐字引用。

## A. conventionalcommits.org v1.0.0
來源：https://www.conventionalcommits.org/en/v1.0.0/

結構（Summary）：
```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

FAQ 逐字短句：
- 初期開發：proceed "as if you’ve already released the product"（意譯：因為使用者想知道什麼修好了、什麼壞了）
- 大小寫：「Any casing may be used, but it’s best to be consistent.」
- 多個 type：「Go back and make multiple commits whenever possible.」
- type 用錯：
  - 規格內的 type 但選錯（如 `fix` 寫成 `feat`）：合併或發布前用 `git rebase -i`；發布後依工具與流程而定（意譯）。
  - 非規格 type（如 `feet`）：「not the end of the world」，只是依規格運作的工具會漏掉（意譯）。
- revert：規格未定義，交由工具作者；建議 `revert` type 加 footer 指出被還原的 SHA。

範例標題（逐字）與提交訊息：
- `feat: allow provided config object to extend other configs`（帶 `BREAKING CHANGE:` footer）
- `feat!: send an email to the customer when a product is shipped`
- `feat(api)!: send an email to the customer when a product is shipped`
- `feat!: drop support for Node 6`（帶 `BREAKING CHANGE:` footer）
- `docs: correct spelling of CHANGELOG`
- `feat(lang): add Polish language`
- `fix: prevent racing of requests`（多段 body，footer：`Reviewed-by: Z`、`Refs: #123`）

規格 16 條的意譯與強度見 `research.md` 的規格表。要逐字核對請直接開來源頁。

## B. Angular commit message guidelines（逐字）
來源：https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md
（Conventional Commits 的 about 頁說明規格承襲自此；規格頁建議的 `build`、`ci`、`docs`、`style`、`refactor`、`perf`、`test` 皆出自此慣例。）

```
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

"The **header** is mandatory and the **scope** of the header is optional."

"Any line of the commit message cannot be longer 100 characters! This allows the message to be easier to read on GitHub as well as in various git tools."

"The footer should contain a closing reference to an issue if any."

**Type** — "Must be one of the following:"
- **build**: Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm)
- **ci**: Changes to our CI configuration files and scripts (example scopes: Travis, Circle, BrowserStack, SauceLabs)
- **docs**: Documentation only changes
- **feat**: A new feature
- **fix**: A bug fix
- **perf**: A code change that improves performance
- **refactor**: A code change that neither fixes a bug nor adds a feature
- **style**: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
- **test**: Adding missing tests or correcting existing tests

**Subject** — "The subject contains a succinct description of the change:"
- use the imperative, present tense: "change" not "changed" nor "changes"
- don't capitalize the first letter
- no dot (.) at the end

**Body** — "Just as in the **subject**, use the imperative, present tense: "change" not "changed" nor "changes". The body should include the motivation for the change and contrast this with previous behavior."

**Footer** — "The footer should contain any information about **Breaking Changes** and is also the place to reference GitHub issues that this commit **Closes**."

"**Breaking Changes** should start with the word `BREAKING CHANGE:` with a space or two newlines. The rest of the commit message is then used for this."

未讀：Angular 頁的 Scope 清單與 Revert 段落。`chore` 不在這一版 Angular 的 type 清單內，Conventional Commits 規格頁則把它列為建議 type，兩邊並不一致。
