# 我的網工學習部落格

網址：https://huikin0527.github.io/blog

用 Obsidian 寫文章，AI 幫忙歸檔、檢查、交稿，Quartz 排版，GitHub Pages 上架。

## 一篇文章的五站

| 站 | 工具 | 誰做 | 做什麼 |
|---|---|---|---|
| 1. 寫稿 | Obsidian | 我 | 在 `content/posts/` 寫 Markdown 文章 |
| 2. 歸檔 | AI agent | AI | 補標籤、整理成 `wiki/` 概念頁、公開前檢查 |
| 3. 交稿 | Git / GitHub 倉庫 | AI 打指令，**我看報告點頭** | `git commit` 存檔、`git push` 上傳 |
| 4. 印刷 | Quartz + GitHub Actions | GitHub 自動 | 把文章排成網頁 |
| 5. 上架 | GitHub Pages | GitHub 自動 | 公開網址 |

## 資料夾

```
blog/
├── raw/          原始素材：講義、截圖、筆記原稿（不公開，只收不改）
├── wiki/         AI 整理的概念頁 + index.md + log.md（不公開）
├── content/      我寫的文章（公開）
│   ├── posts/        文章
│   ├── attachments/  圖片
│   └── templates/    文章範本（不發布）
├── AGENTS.md     給 AI 的館規
├── CLAUDE.md     讓 Claude Code 讀 AGENTS.md
├── .gitignore    閉架清單：擋住 raw、wiki、個人設定
└── README.md     這份說明
```

其他資料夾（`quartz/`、`docs/`、`node_modules/` 等）是 Quartz 的程式，不用動。

## 我只做兩件事

1. **寫**：Obsidian 開啟這個 `blog` 資料夾，新增文章（插入「文章範本」，預設 `draft: true`）。
2. **點頭**：看 AI 的報告，確認交出去的清單**只有文章**，沒有 raw、wiki、帳號、金鑰、沒遮的截圖，才回 OK。

## 常用說法（對 AI）

- 「幫我整理 content/posts/xxx.md」→ 歸檔進 wiki
- 「幫我發布」→ 檢查、commit、報告，等我 OK 才 push
- 「我學過哪些網路概念？附出處」→ 記憶發言人
- 「幫我檢查 wiki」→ 健檢

## 自己動手時的指令

```
npx quartz build --serve    # 本機預覽 http://localhost:8080
git status                  # 看這次要交出去的清單
git add .                   # 加入（.gitignore 會自動擋住 raw、wiki）
git commit -m "說明"        # 存檔
git push                    # 上傳，1–2 分鐘後網站更新
```

## 網站沒更新時，照五站查

1. 有沒有交稿？`git status` 是否乾淨、`git log` 有沒有新的 commit、有沒有 push。
2. 印刷跑完了沒？GitHub 倉庫的 **Actions** 分頁是綠勾還是紅叉。
3. 文章是不是還是 `draft: true`？
