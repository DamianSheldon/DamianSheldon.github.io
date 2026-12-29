---
layout: post
title: "iOS App Cache"
date: 2014-11-25 16:36:04 +0800
last_modified_at: 2026-12-29 20:00:00 +0800
comments: true
published: true
categories: [iOS]
keywords: iOS 缓存, NSURLCache, NSCache, NSKeyedArchiver, Core Data, SQLite, 预缓存, 按需缓存
description: "梳理 iOS App 的两大缓存策略（预缓存与按需缓存）以及四种按需缓存方案（URL 缓存、数据模型归档缓存、Core Data、SQLite），附选型对比表与线程安全、内存缓存实践建议。"
---

在移动网络环境下，iOS App 几乎都依赖接口数据。合理的缓存既能缓解弱网或离线时的体验问题，也能节省用户流量、降低服务端压力。按加载时机划分，主要有两种策略：**预缓存**和**按需缓存**。

## 两种缓存策略

### 1. 预缓存（Pre-caching）

应用启动后开启后台任务，提前把用户大概率会浏览的数据拉取到本地，并以结构化格式保存（例如 Core Data 或 SQLite），确保无网时也能浏览甚至离线编辑。适合新闻客户端、词典、离线地图等场景。

### 2. 按需缓存（On-demand Caching）

工作原理类似于浏览器缓存：发起请求后把响应在本地保留一份，只要未过期就直接复用。iOS 中主要有四种实现方式（按推荐优先级排序）：

1. **URL 缓存（`NSURLCache`）**
2. **数据模型缓存（`NSCoding` / `Codable` + 磁盘文件）**
3. **Core Data**
4. **SQLite**

<!-- more -->

## 四种按需缓存方案对比

| 方案 | 适用场景 | 优点 | 注意事项 |
| --- | --- | --- | --- |
| **NSURLCache** | 遵循 HTTP 缓存头的 GET 接口与图片/静态资源 | 系统原生支持、改动成本最低 | 依赖服务端正确返回 `Cache-Control` / `ETag` |
| **数据模型缓存** | 轻量对象列表、配置、用户最近浏览快照 | 实现简单、与业务模型贴近 | 频繁读写建议叠加 `NSCache` 内存缓存 |
| **Core Data** | 有复杂对象关系、需查询排序与离线编辑 | 查询能力强、与 UIKit/SwiftUI 集成好 | 引入和维护复杂度较高，需权衡成本 |
| **SQLite** | 大数据量结构化存储、跨平台共享 schema | 灵活高效、生态成熟 | 注意线程安全配置（如串行化访问或使用 FMDB/GRDB） |

## 各方案实践要点

### 1. URL 缓存（`NSURLCache`）

如果服务端设计规范，严格遵循 HTTP/1.1 缓存语义（如 `Cache-Control`、`Expires`、`ETag`、`Last-Modified`），`NSURLCache` 是性价比最高的方案。启动时可根据需要设置内存与磁盘容量：

```objective-c
NSURLCache *cache = [[NSURLCache alloc] initWithMemoryCapacity:20 * 1024 * 1024
                                                  diskCapacity:100 * 1024 * 1024
                                                      diskPath:@"app_url_cache"];
[NSURLCache setSharedURLCache:cache];
```

### 2. 数据模型缓存

早期 Objective-C 通常让模型遵循 `NSCoding`（现代推荐 `NSSecureCoding`）并用 `NSKeyedArchiver` 归档写入 `Caches` 目录；Swift 中则推荐直接使用 `Codable` 序列化为 JSON/PropertyList。

> **小技巧**：在磁盘缓存前面再加一层**内存缓存（`NSCache`）**有两个好处：一是减少闪存频繁读写、延长设备寿命；二是避免重复反序列化，读取速度更快。`NSCache` 在系统内存紧张时还会自动回收，比普通 `NSDictionary` 更安全。

### 3. Core Data

适合数据存在复杂关联（如一对多）、需要 `NSPredicate` 筛选排序或撤销/离线同步的场景。如果只是缓存几份接口返回 JSON，使用 Core Data 往往杀鸡用牛刀，需先权衡复杂度是否值得。

### 4. SQLite

直接使用 SQLite C API 时，务必关注当前二进制包的编译选项及**线程安全模式**（`Serialized`、`Multi-thread` 或 `Single-thread`）。工程实践中一般会通过串行队列统一管理连接，或采用成熟的封装库（如 Objective-C 下的 FMDB、Swift 下的 GRDB）。

## 补充提醒

- 可重建的缓存文件应放在 `Library/Caches` 目录，而不是 `Documents` 目录，否则不仅会占用 iCloud 备份空间，还可能导致 App Store 审核被拒。
- 所有缓存都需要设计**过期策略**与**版本号/容量淘汰机制**，避免老数据结构导致反序列化崩溃或磁盘膨胀。

## Reference

- *iOS 6 Programming: Pushing the Limits*
- 相关阅读：[iOS Networking Programming -- NSURLProtocol](/blog/ios-networking-programming-nsurlprotocol.html)
