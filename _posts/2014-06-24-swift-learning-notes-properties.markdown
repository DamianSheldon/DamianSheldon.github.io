---
layout: post
title: "Swift Learning Notes -- Properties"
date: 2014-06-24 15:28:20 +0800
last_modified_at: 2026-12-29 20:00:00 +0800
comments: true
published: true
categories: [iOS]
keywords: Swift, Properties, 存储属性, 计算属性, 属性观察器, lazy, willSet, didSet, static, class, iOS
description: "Swift 属性机制学习笔记，系统梳理存储属性、延迟加载（lazy）、计算属性、类型属性（static/class）与属性观察器（willSet/didSet）的用法及 Swift 演进变化。"
---

> 时代背景提示：本文初稿写于 2014 年 Swift 1.0 时期，已修正拼写并补充现代 Swift 写法对照（例如 `@lazy` 已变为 `lazy`，`class` 从 Swift 1.2 起也可用于计算属性，而类型存储属性统一使用 `static`）。

## Properties

> “Properties associate values with a particular class, structure, or enumeration.” -- Apple

Swift 中的属性可以分为两大类：**类型属性（Type Properties）**和**实例属性（Instance Properties）**，按存储方式又分为**存储属性（Stored Properties）**和**计算属性（Computed Properties）**。

## Type Properties（类型属性）

属于类型本身而非某个实例的属性称为类型属性。

1. **值类型（`struct`、`enum`）**：使用关键字 `static`，可定义存储型和计算型类型属性。
   - **注意**：存储型类型属性**必须**提供默认值，因为类型本身没有初始化器来为它赋值。
2. **引用类型（`class`）**：
   - 使用 `static` 定义存储型或不可重写的计算型类型属性；
   - 使用 `class` 定义允许子类重写的计算型类型属性（Swift 1.0 早期曾限制 `class` 仅用于计算属性，不能定义存储型类型属性）。

<!-- more -->

## Instance Properties（实例属性）

### 1. Stored Properties（存储属性）

存储属性是作为类或结构体实例一部分存储的常量（`let`）或变量（`var`）：

```swift
struct FixedLengthRange {
    var firstValue: Int
    let length: Int
}
```

**延迟存储属性（Lazy Stored Property）**：直到第一次被访问时才计算初始值的属性。在 Swift 1.0 中写作 `@lazy`，现代 Swift 中直接使用关键字 `lazy`（必须是 `var`，不能是 `let`）：

```swift
class DataManager {
    lazy var importer = DataImporter()
}
```

### 2. Computed Properties（计算属性）

计算属性不直接存储值，而是提供 `getter` 和可选的 `setter`，间接地读取或设置其他属性和值（可用于 `class`、`struct` 和 `enum`）：

```swift
struct Rect {
    var origin: CGPoint
    var size: CGSize
    var center: CGPoint {
        get {
            CGPoint(x: origin.x + size.width / 2,
                    y: origin.y + size.height / 2)
        }
        set {
            origin.x = newValue.x - size.width / 2
            origin.y = newValue.y - size.height / 2
        }
    }
}
```

## Property Observers（属性观察器）

属性观察器用来监听并响应属性值的变化，可以同时或单独定义以下两个回调：

- **`willSet`**：在新值被存储**之前**调用（默认参数名 `newValue`）。
- **`didSet`**：在新值被存储**之后**立即调用（默认参数名 `oldValue`）。

```swift
class StepCounter {
    var totalSteps: Int = 0 {
        willSet(newTotalSteps) {
            print("即将更新为 \(newTotalSteps)")
        }
        didSet {
            if totalSteps > oldValue {
                print("增加了 \(totalSteps - oldValue) 步")
            }
        }
    }
}
```

> 提示：在初始化器内部对属性赋初值时，不会触发 `willSet` 和 `didSet`；在 `didSet` 内部再次修改自身属性也不会造成递归触发。

## 相关阅读

- [The Swift Programming Language 学习笔记](/blog/the-swift-programming-language.html)
- [Swift Learning Notes -- Initialization](/blog/swift-learning-notes-initialization.html)
