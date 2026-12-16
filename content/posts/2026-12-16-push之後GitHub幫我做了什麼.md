---
title: push 之後 GitHub 幫我做了什麼
date: 2026-12-16
draft: false
tags: [工具/git, GitHub]
description: 打開 deploy.yml 看懂 GitHub Actions 的兩站：build 印刷、deploy 上架。
---

## 一句話
我 `git push` 到 main 之後，GitHub Actions 會照 `.github/workflows/deploy.yml` 自動做兩件事：先 **build**（把文章印成網站），成功了才 **deploy**（把網站放上 GitHub Pages）。

## 兩站在做什麼
| 站 | 做的事 | 比喻 |
|---|---|---|
| build | 在雲端電腦抓下倉庫、裝好 Node 和套件，用 Quartz 把 Markdown 轉成網頁，打包起來 | 印刷 |
| deploy | 等 build 成功（`needs: build`），把打包好的網頁放上網站 | 上架 |

## 我注意到的事
- 觸發條件寫在 `on: push: branches: main`，所以只要推到 main 就會自動跑，不用自己按。
- build 如果失敗，deploy 根本不會開始，網站會維持上一版，不會壞掉。
- 標了 `draft: true` 的文章，build 時不會被印出來。

## 待釐清
- build 失敗時，要去 Actions 頁面的哪裡看錯誤訊息？（下一個練習就來試）
