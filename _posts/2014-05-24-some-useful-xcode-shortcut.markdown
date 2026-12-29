---
layout: post
title: "Xcode & macOS 常用快捷键速查"
date: 2014-05-24 21:11:02 +0800
last_modified_at: 2026-12-29 20:00:00 +0800
published: true
comments: true
categories: [iOS]
keywords: Xcode 快捷键, macOS 快捷键, 截图快捷键, 键盘符号, iOS 开发效率
description: "整理 macOS 键盘修饰符符号对照、Xcode 高频导航/编辑/构建/调试/Interface Builder 快捷键以及 macOS 常用截图快捷键，方便日常开发快速查阅。"
---

开发时把手留在键盘上能省下大量零碎时间。这里整理了一份常用的 **macOS 符号对照表**、**Xcode 高频快捷键** 和 **macOS 截图快捷键**。

<!-- more -->

## macOS 修饰键符号对照

| Symbol | Key |
| --- | --- |
| ⌘ | Command |
| ⌃ | Control |
| ⌥ | Option (Alt) |
| ⇧ | Shift |
| ⇪ | Caps Lock |
| fn | Function |

## Xcode 常用快捷键

### 导航与查找

| 快捷键 | 作用 |
| --- | --- |
| `⇧ ⌘ O` | Open Quickly：快速打开文件或跳转到符号 |
| `⇧ ⌘ F` | 全局搜索（Find in Project） |
| `⌃ ⌘ ↑ / ↓` | 在 `.h` 头文件与 `.m` 实现文件间切换 |
| `⌃ ⌘ ← / →` | 在浏览历史中前进 / 后退 |
| `⌘ Click` | 跳转到定义（或按住 `⌥ Click` 查看快速文档） |
| `⌘ 1 ~ 9` | 切换左侧 Navigator 面板 |

### 编辑与 Interface Builder

| 快捷键 | 作用 |
| --- | --- |
| `⌘ /` | 注释 / 取消注释当前行或选中代码块 |
| `⌃ I` | 自动重新缩进选中代码 |
| `⌥ ⌘ [` / `]` | 上下移动当前行 |
| `⌃ ⌘ E` | Edit All in Scope（局部重命名变量） |
| `⌃ ⇧ Click`（ViewController） | 在 Interface Builder 中弹出当前位置叠放的所有视图层级，方便精确选中 |
| `⌥ ⇧ Click` | 在辅助编辑器或 Preview 中打开多个预览窗口 |

### 构建、运行与调试

| 快捷键 | 作用 |
| --- | --- |
| `⌘ B` | Build（编译） |
| `⌘ R` | Run（运行） |
| `⌘ .` | Stop（停止运行） |
| `⇧ ⌘ K` | Clean Build Folder |
| `⌘ \` | 添加 / 移除断点 |
| `F6` / `F7` / `F8` | 单步跳过（Step Over）/ 单步进入（Step Into）/ 跳出函数（Step Out） |
| `⌃ ⌘ Y` | 继续执行（Continue） |

## macOS 截图快捷键

| 快捷键 | 作用 |
| --- | --- |
| `⌘ ⇧ 3` | 截取全屏并保存为文件 |
| `⌘ ⇧ 4` | 框选区域截图并保存为文件 |
| `⌘ ⇧ 4`，再按 `Space`，点击窗口 | 截取指定窗口并保存为文件 |
| `⌘ ⌃ ⇧ 3` | 截取全屏并复制到剪贴板 |
| `⌘ ⌃ ⇧ 4` | 框选区域截图并复制到剪贴板 |
| `⌘ ⌃ ⇧ 4`，再按 `Space`，点击窗口 | 截取指定窗口并复制到剪贴板 |
| `⌘ ⇧ 5` | 打开截图与录屏工具栏（macOS Mojave 及以上） |
