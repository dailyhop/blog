---
title: VLAN
aliases:
  - 虛擬區域網路
  - Virtual LAN
tags:
  - wiki/概念
  - 網路/交換
description: 在同一台交換器上，用設定切出多個互相隔離的廣播網域。
---

**VLAN（Virtual LAN，虛擬區域網路）** 是在第二層（見 [[OSI 模型]]）把一台實體交換器切成多個邏輯網段的技術。不同 VLAN 的主機彼此收不到廣播，要互通必須經過路由。

## 重點
- 每個 VLAN 是一個獨立的廣播網域。
- 存取埠（access port）只屬於一個 VLAN。
- 交換器之間要承載多個 VLAN，需要把埠設為 [[Trunk]]。

## 出現在這些文章
- [[2026-12-14-第一次切VLAN]]：在 Packet Tracer 上建立 VLAN 10 並指派埠。

## 待釐清
- VLAN 之間的路由（Router-on-a-stick、三層交換器）。
