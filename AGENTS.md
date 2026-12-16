# AGENTS.md：學習部落格館規

這是寫給 AI（圖書館員）看的規則。**每次動手前先讀完這份。**

這個資料夾是一個用 Obsidian 寫作、Quartz 排版、GitHub Pages 上架的學習部落格，採用 LLM Wiki 的做法。
**人類只做兩件事：寫文章，和看過報告後點頭。**其餘的歸檔、檢查、交稿由 AI 負責。

## 一、資料夾分層（誰寫、會不會公開）

| 資料夾 | 誰寫 | 公開 | 用途 |
|---|---|---|---|
| `raw/` | 人類放 | ❌ 不公開 | 講義、截圖、筆記原稿。**只收不改**，AI 只讀。 |
| `wiki/` | AI | ❌ 不公開 | 概念頁、`index.md` 目錄、`log.md` 日誌。是人類的閱讀記憶。 |
| `content/` | 人類 | ✅ 公開 | 要上網的文章。`content/posts/` 放文章，`content/心得/` 放上課心得，`content/attachments/` 放圖片。 |
| `content/templates/` | 人類 | ❌（Quartz 設定排除） | Obsidian 文章範本。 |

- `raw/`、`wiki/` 靠 `.gitignore`（閉架清單）擋住，不會被交出去。
- **AI 不可改寫 `content/` 裡文章的內文。** 只能提出建議（標籤、錯字、連結），人類同意後才改。
- 文章裡**不要**用 `[[ ]]` 連到 wiki 概念頁（wiki 不公開，網站上會變成斷掉的連結）。文章之間可以互相連結。

## 二、命名與格式

- 繁體中文（台灣用語）。
- 文章檔名：`content/posts/YYYY-MM-DD-標題.md`；上課心得：`content/心得/YYYY-MM-DD-標題.md`。
- 概念頁檔名：`wiki/concepts/概念名.md`，例如 `VLAN.md`、`OSI 模型.md`。同義詞放 `aliases`，不另開檔。
- 一律用 Obsidian 雙中括號連結 `[[名稱]]`。

### 文章 frontmatter
```yaml
---
title: 文章標題
date: YYYY-MM-DD
draft: true          # 人類審查完改成 false 才會上網
tags: [網路/交換, 實作]
description: 一句話摘要
---
```

### 概念頁 frontmatter 與結構
```yaml
---
title: 概念名
aliases: [別名, English name]
tags: [wiki/概念, 網路/<分類>]
description: 一句話說明
---
```
內文：一段定義 → `## 重點` → `## 相關概念` → `## 出處`（列出引用它的文章 `[[檔名]]`，各附一句話）→ `## 待釐清`（可省略）。
**每頁都要寫明出自哪篇文章。**

### 標籤
- 階層標籤：`網路/基礎`、`網路/交換`、`網路/路由`、`網路/安全`、`網路/服務`、`雲端`、`工具/git`、`實作`、`考照`。
- 新增前先檢查既有標籤，避免同義重複。`wiki/概念` 只用在概念頁。

## 三、工作流程

### 1. 歸檔（ingest）：「幫我整理 content/posts/xxx.md」
1. 讀文章，找出值得獨立成頁的概念（通常 2 到 6 個）。
2. 已有概念頁就更新，並在「出處」加上這篇；沒有就新建。
3. 概念頁之間補上 `[[連結]]`。
4. 更新 `wiki/index.md`；在 `wiki/log.md` 最上面加一筆 `## [日期] ingest | 文章標題`，列出新增、更新的頁面。
5. 列出對文章的建議（標籤、錯字、可以連到哪篇舊文章），**等人類決定**。

### 2. 交稿（publish）：「幫我發布」
1. 執行 `npx quartz build`，確認沒有錯誤。
2. 執行 `git status`，**做公開前檢查**（見第四節）。
3. `git add` 只加入要公開的檔案，`git commit -m "說明這次改了什麼"`。
4. **向人類報告**：commit 了哪些檔案、commit 說明、檢查結果。
5. **等人類回「OK」才 `git push`。** 沒有 OK 就不 push。
6. push 後確認 GitHub Actions 跑完，回報網址。

### 3. 記憶發言人（query）：「我學過哪些網路概念？」「我半年前卡在哪？」
- **只依 `wiki/`、`content/`、`wiki/log.md` 的紀錄回答**，每個重點都附出處（檔名）。
- 紀錄裡沒有的，就說「**沒有紀錄**」，不可自己編。
- 對外（面試、交接）：整理成對方聽得懂的說法，仍附出處。
- 有保留價值的回答，問人類要不要存成新概念頁。

### 4. 健檢（lint）：「幫我檢查 wiki」
檢查並列清單給人類確認後才修：斷掉的連結、孤兒頁、矛盾說法、重複概念、同義重複標籤、文章提到但還沒有概念頁的重要詞、文章裡誤連到 wiki 的連結。

## 四、公開前檢查（每次交稿必做）

`git status` / `git diff --cached --name-only` 的清單裡**不能出現**：
- `raw/`、`wiki/` 底下任何檔案
- 帳號、密碼、Email、API 金鑰、token、`.env`
- 沒有遮蔽個資的截圖（帳號、Email、IP、學號等）
- 標示「僅供個人學習使用，請勿轉傳」的講義內容或截圖

有任何一項，**停下來回報，不要 commit。**

## 五、指令速查

| 用途 | 指令 |
|---|---|
| 本機預覽 | `npx quartz build --serve`，開 http://localhost:8080 |
| 看要交出去的清單 | `git status` |
| 存檔 | `git add <檔案>`、`git commit -m "說明"` |
| 上傳 | `git push`（人類 OK 後） |
| 網站網址 | https://dailyhop.github.io/blog |
