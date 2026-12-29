---
layout: post
title: "Swift Learning Notes -- Initialization"
date: 2014-06-24 11:33:28 +0800
last_modified_at: 2026-12-29 20:00:00 +0800
comments: true
published: true
categories: [iOS]
keywords: Swift, Initialization, 初始化, Designated Initializer, Convenience Initializer, 两段式初始化, iOS
description: "Swift 初始化机制学习笔记，梳理值类型（Struct/Enum）与引用类型（Class）的初始化差异、Designated 与 Convenience 初始化器委派规则、两段式初始化、自动继承规则及 required/failable 初始化器。"
---

> 时代背景提示：本文初稿写于 2014 年 Swift 1.0 时期，2026 年补全了两段式初始化、`required` 与可失败初始化器说明。

## Initialization

> “Initialization is the process of preparing an instance of a class, structure, or enumeration for use. This process involves setting an initial value for each stored property on that instance and performing any other setup or initialization that is required before the new instance is ready for use.” -- Apple Inc.

从苹果的介绍可以得出初始化的两个核心要点：

1. 为实例的每一个**存储属性**设置初始值；
2. 进行其他必要的准备工作。

`class`、`struct` 和 `enum` 的初始化规则略有不同，根本原因在于 `class` 支持继承（引用类型），而 `struct` 和 `enum` 是值类型（Value Type）。

## Value Type Initialization（值类型）

1. **为存储属性设置默认值**：
   - 如果结构体所有存储属性都有默认值且未自定义任何初始化器，Swift 会自动提供**默认初始化器（Default Initializer）**。
   - 即使没有提供默认值，只要未自定义初始化器，结构体也会自动获得**逐一成员初始化器（Memberwise Initializer）**。
2. **自定义初始化方法**：Swift 会自动将初始化方法的参数作为外部参数名（现代 Swift 中可用 `_` 显式省略外部标签）。

<!-- more -->

## Reference Type Initialization（引用类型）

类的所有存储属性（包括继承自父类的属性）都必须在初始化期间赋初值。Swift 为类提供了两种初始化器：

- **Designated Initializer（指定初始化器）**：类的主初始化器，负责初始化本类引入的所有属性，并**向上调用（delegate up）**父类的指定初始化器。
- **Convenience Initializer（便捷初始化器）**：辅助初始化器，只能**横向调用（delegate across）**本类的其他初始化器，且最终必须落到一个指定初始化器上。

一句话记忆：**Designated 向上委派，Convenience 横向委派。**

### 两段式初始化（Two-Phase Initialization）

Swift 的类初始化分两个阶段完成，以保证内存安全：

- **第一阶段**：每个类依次为自己引入的所有存储属性赋初值；在所有存储属性都有确定值之前，不能调用实例方法或读取实例属性。
- **第二阶段**：所有属性就绪后，每个类再有机会进一步自定义属性值或执行依赖 `self` 的逻辑。

### 初始化器的自动继承规则

Swift 中子类默认不继承父类的初始化器，但在子类为自己新引入的所有属性都提供了默认值的前提下，满足以下两条规则即可自动继承：

- **Rule 1**：如果子类没有定义任何 `designated` 初始化器，它会自动继承父类的所有 `designated` 初始化器。
- **Rule 2**：如果子类实现了父类的所有 `designated` 初始化器（无论是通过 Rule 1 继承，还是手动重写），它会自动继承父类的所有 `convenience` 初始化器。

> 提示：子类可以用 `convenience` 初始化器去实现父类的 `designated` 初始化器（加上 `override`）。

### 补充：`required` 与可失败初始化器（`init?`）

- **`required init`**：标记在父类初始化器上，强制要求所有子类必须实现（如果子类满足自动继承条件则可免写）。
- **`init?`（Failable Initializer）**：当参数不合法或资源缺失导致无法构造实例时，允许初始化返回 `nil`。

## 相关阅读

- [The Swift Programming Language 学习笔记](/blog/the-swift-programming-language.html)
- [Swift Learning Notes -- Properties](/blog/swift-learning-notes-properties.html)
