---
date: '2026-12-29T01:38:51+08:00'
draft: false
title: '课务通的一些实现与技术'
tags: [Go, Laravel Go, Web]
categories: [后端, 课务通]
---

课务通是为了解决教务排课中的一系列难题而产生的系统，历经Electron、Tauri，tauri-sidecar等多次重写后，发现了一些桌面端适配难题以及数据同步难题，最终还是决定使用web方向，恰巧Laravel Go推出，无条件选择了Laravel，在编写中遇到了一些技术难题与心得将在以下进行讲述。
