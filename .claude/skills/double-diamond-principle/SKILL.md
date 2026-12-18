---
name: double-diamond-principle
description: 用 Design Council 的雙鑽石模型（Discover 探索、Define 定義、Develop 發展、Deliver 交付）在動手實作前先理解問題、收斂範圍、比較做法並小範圍驗證。只要使用者要開發新功能、做產品或專案、需求模糊、想「先想清楚再做」、要釐清問題或評估多個方案，即使沒提到 Double Diamond 也要使用。開發功能時應在寫程式前最先啟用。Use before building any feature or product, when requirements are vague, or when choosing between approaches.
---

# double-diamond-principle（雙鑽石原則）

核心：先**做對的事**（第一個鑽石：弄清楚問題），再**把事做對**（第二個鑽石：探索並驗證解法）。每個鑽石都是「先發散、再收斂」。依據 Design Council 的 Double Diamond 與 Framework for Innovation，來源見 `references/research.md`。

它描述的是思考節奏，不是死板的關卡。官方明說這不是線性流程：學到新資訊時要回頭修正前面的判斷。

## 四個階段

官方原文（Design Council，逐字，詳見 `references/official-quotes.md`）：

- **Discover**（發散）：「The first diamond helps people understand, rather than simply assume, what the problem is.」
- **Define**（收斂）：「The insight gathered from the discovery phase can help you to define the challenge in a different way.」
- **Develop**（發散）：「The second diamond encourages people to give different answers to the clearly defined problem,」
- **Deliver**（收斂）：「Delivery involves testing out different solutions at small-scale, rejecting those that will not work」，並改進可行的。

歷史頁的補充：Define 是「make sense of the findings, understanding how user needs and the problem align」；Develop 是「developing, testing and refining multiple potential solutions」；Deliver 是「selecting a single solution that works and preparing it for launch」。官方明說 Discover 與 Develop 是發散階段；Define、Deliver 為收斂是依雙鑽石結構的推論。

本 skill 為軟體開發所做的轉譯（**非官方原文**）：

| 階段 | 在軟體開發裡怎麼做 |
|---|---|
| Discover | 這個功能是給誰用？他們現在怎麼做？痛點是什麼？專案裡已有什麼？ |
| Define | 一句話的問題陳述、這次的範圍、明確不做什麼、驗收條件 |
| Develop | 列 2~3 種可行做法與取捨，必要時做小原型或 spike |
| Deliver | 選定做法、實作最小可行版本、跑測試、整合 |

## 使用方式

依需求大小調整份量：小功能用幾行文字帶過，大功能才展開。目標是在寫程式前用最少的篇幅確認方向，不是產出文件。

1. **Discover**：先看專案現況（讀相關程式、README、既有功能）。需求中有會改變做法的缺口時，向使用者問 1~3 個最關鍵的問題（誰用、成功長什麼樣、限制）；能從專案查到的答案不要問。不要先假設解法。
2. **Define**：寫出並請使用者確認：
   - 問題陳述（一句話）
   - 本次範圍（in）與不做的事（out）
   - 驗收條件（可驗證）
   範圍要收斂到「一次只做一個足夠小的功能」。
3. **Develop**：提出 2~3 種做法，各給取捨，附一個推薦並說明理由。若有高不確定性，先做小範圍試驗（spike、最小原型、單一測試）再決定，不要憑感覺選。
4. **Deliver**：實作選定的做法，先從最小可行版本開始，用測試驗證；不行的就淘汰或調整。
5. **回頭修正**：實作中若發現新資訊推翻前面的假設（需求其實不同、做法行不通），明講「我之前判斷 X，現在發現 Y，所以改為 Z」，必要時回到 Define 重新確認範圍，不要硬做完。

## 四個原則（Framework for Innovation）

原則名稱為官方原文，後面是官方說明的意譯：

- **Put people first**：先理解使用服務的人，以及他們的需求、優勢與期望。
- **Communicate visually and inclusively**：幫助大家對問題與點子有共同理解。
- **Collaborate and co-create**：一起工作，並從他人做法取得靈感。
- **Iterate, iterate, iterate**：及早發現錯誤、避免風險、建立對點子的信心。

官方原文：「This is not a linear process as the arrows on the diagram show.」

## 注意

- 與使用者的確認要有節制：Define 的範圍與 Develop 的方案選擇是兩個值得停下來確認的點；使用者已明確指定做法時，不要硬湊替代方案。
- 官方頁面沒有列出各階段的具體方法清單，「軟體開發」那張表是為了本 skill 的用途所做的轉譯，不是官方原文。
- 起源年份官方頁面有兩種說法（2003／2004），需要引用時標明出處。

## 完成後回報（與其他開發 skills 併用時）

用簡短幾行說明這次怎麼用雙鑽石：問題陳述與範圍（做／不做）、考慮過的做法與選定理由、做了什麼小範圍驗證、有沒有因新資訊回頭修正（修了什麼）。

## 來源

- https://www.designcouncil.org.uk/our-resources/the-double-diamond/
- https://www.designcouncil.org.uk/our-resources/framework-for-innovation/
- https://www.designcouncil.org.uk/resources/the-double-diamond/history-of-the-double-diamond/

詳細整理與未能核對項目（Eleven lessons PDF 404、2019 更新頁、Methods Bank 細節）見 `references/research.md`。
