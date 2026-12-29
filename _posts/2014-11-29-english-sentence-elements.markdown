---
layout: post
title: "英语句子成分"
date: 2014-11-29 22:38:03 +0800
last_modified_at: 2026-12-29 20:00:00 +0800
comments: true
published: true
categories: [英语]
keywords: 英语语法, 英语句子成分, 主语, 谓语, 宾语, 定语, 状语, 补语, 表语, English Sentence Elements
description: "系统梳理英语句子的七大核心成分——主语、谓语、宾语、定语、状语、补语与表语，给出定义、常见充当词类、双语例句、完整长难句拆解和速查对比表，承接前两篇英语笔记。"
---

在上一篇[《英语句子》](/blog/english-sentence.html)里，我们梳理了句子的基本结构与五大基本句型（本系列开篇见[《英语笔记开篇》](/blog/english-basic.html)）。把一个英语句子拆开来看，它主要由 **7 种句子成分**组成：**主语、谓语、宾语、定语、状语、补语、表语**。理解每种成分“回答什么问题”以及“由什么充当”，是读懂技术文档长难句和写出清晰英文句子的关键。

> 一句话记忆法：**主谓宾（或主系表）搭骨架，定状补做修饰与补充。**

## 速查总表

| 句子成分 | 英文 | 回答的问题 / 作用 | 常见充当形式 |
| --- | --- | --- | --- |
| 主语 | Subject (S) | 谁 / 什么发出动作或被陈述 | 名词、代词、动名词、不定式、从句 |
| 谓语 | Predicate / Verb (V) | 主语做什么 / 处于什么状态 | 实义动词、系动词、情态/助动词 + 动词 |
| 宾语 | Object (O) | 动作作用的对象是谁 / 什么 | 名词、代词、动名词、不定式、从句 |
| 表语 | Predicative (P) | 说明主语的身份、性质或状态（跟在系动词后） | 形容词、名词、介词短语、分词、从句 |
| 定语 | Attribute (Attr.) | 修饰名词，说明“什么样的 / 哪一个” | 形容词、名词、介词短语、分词、定语从句 |
| 状语 | Adverbial (Adv.) | 修饰动词/形容词/整句，说明时间、地点、方式、原因等 | 副词、介词短语、分词、状语从句 |
| 补语 | Complement (C) | 补充说明主语或宾语的状态、结果 | 形容词、名词、不定式、分词、介词短语 |

<!-- more -->

## 1. 主语（Subject）

主语是句子的陈述对象，说明“谁”或“什么”发出动作，或者句子在谈论谁。

常见充当形式与例句：

- **名词 / 代词**：*The server* restarted automatically.（服务器自动重启了。）
- **动名词（V-ing）**：*Reading official documentation* improves your engineering skills.（阅读官方文档能提升工程能力。）
- **动词不定式（to do）**：*To optimize this query* requires an index.（优化这条查询需要建索引。）
- **形式主语 It + 真正主语**：*It* is important **to keep functions small**.（保持函数短小很重要。）
- **主语从句**：*What matters most* is readability.（最重要的是可读性。）

## 2. 谓语（Predicate / Verb）

谓语对主语作陈述，说明主语的动作或状态。英语中谓语的核心一定是**动词**，并且需要体现**时态、语态和主谓一致**。

常见类型：

- **单个实义动词**：The build *failed*.（构建失败了。）
- **助动词 / 情态动词 + 动词原形或分词**：The cache *has been cleared*.（缓存已经被清理了。）
- **系动词 + 表语构成复合谓语**：The API *is* fast.（这个接口很快。）

> 常见易错点：一个简单句通常只有**一套**谓语动词；如果出现第二个动作，一般要变成非谓语动词（`to do` / `doing` / `done`）或放进从句里。

## 3. 宾语（Object）

宾语是及物动词或介词支配的对象，说明动作作用在谁或什么身上。

- **直接宾语与间接宾语**：She sent **me**（间接宾语）**a pull request**（直接宾语）.（她给我发了一个 PR。）
- **介词宾语**：We depend on **reliable logs**.（我们依赖可靠的日志。）
- **宾语从句**：I think **that this design is simpler**.（我认为这个设计更简洁。）

## 4. 定语（Attribute）

定语用来修饰或限定**名词或代词**，相当于中文里“……的”。

英语定语有一个很重要的规律——**短前长后**：

- **前置定语（单个词）**：a *fast* response（快速的响应）、a *configuration* file（配置文件）。
- **后置定语（短语或从句）**：
  - 介词短语：the file *in the root directory*（根目录下的文件）
  - 分词短语：the bug *reported yesterday*（昨天反馈的缺陷）
  - 定语从句：the service *that handles payments*（处理支付的服务）

读英文技术文档时，遇到名词后面跟长串修饰语，先抓中心名词，再往后看定语限定了哪一类对象，阅读速度会快很多。

## 5. 状语（Adverbial）

状语用来修饰动词、形容词、副词或整个句子，交代动作发生的**时间、地点、方式、原因、目的、条件、让步或程度**。

常见例句：

- **时间**：The job runs *every night*.（任务每晚运行。）
- **地点**：Store the secrets *in environment variables*.（把密钥存放在环境变量里。）
- **方式**：He debugged the issue *patiently*.（他耐心地排查了这个问题。）
- **原因 / 目的 / 条件**：*If the request times out*, the client retries three times.（如果请求超时，客户端会重试三次。）

## 6. 补语（Complement）

补语用来**补充说明主语或宾语**的状态、身份或结果。日常写作中接触最多的是**宾语补足语（Object Complement）**，因为少了它，句子的意思往往不完整。

- **形容词作宾补**：Keep the code **clean**.（保持代码整洁。）
- **名词作宾补**：They named the service **Gateway**.（他们把这个服务命名为 Gateway。）
- **不定式作宾补**：The framework allows you **to register plugins**.（框架允许你注册插件。）
- **分词作宾补**：We saw the latency **dropping**.（我们看到延迟在下降。）

判断“双宾语”还是“宾语 + 宾补”的小技巧：在后面两个成分之间加上 **be 动词**读一读——如果逻辑成立，通常是**宾补**（例如 *The code is clean* 成立）；如果不成立，通常是**双宾语**（例如 *I am a pull request* 不成立）。

## 7. 表语（Predicative）

表语跟在**系动词**（如 `be`、`become`、`seem`、`look`、`stay`、`remain`、`feel`）后面，用来说明主语“是什么”“怎么样”或“处于什么状态”。

- **名词作表语**：Redis is **an in-memory data store**.（Redis 是一个内存数据存储。）
- **形容词作表语**：This solution seems **practical**.（这个方案看起来可行。）
- **介词短语作表语**：The deployment is **in progress**.（部署正在进行中。）
- **表语从句**：The problem is **that the index is missing**.（问题是缺少索引。）

> 表语和宾语的区别：动作动词后面接的是**宾语**（动作承受者，例如 *He read a book.*）；系动词后面接的是**表语**（描述主语本身，例如 *The book is useful.*）。

## 实战拆解：分析一个技术文档长句

原句：

> **Developers** *(主语)* **carefully** *(方式状语)* **review** *(谓语)* **every change** *(宾语)* **submitted to the main branch** *(后置定语，修饰 change)* **to keep the codebase stable** *(目的状语，其中 stable 是宾补)*.

中文翻译：开发者会仔细审查提交到主分支的每一处改动，以保持代码库稳定。

先剥离出主干 **Developers review every change.**，再依次把状语、后置定语和补语挂回对应位置，结构就一目了然。

## 常见问题（FAQ）

**1. 一定要把每个词的成分都背下来吗？**
不需要死抠学院派分类。工程阅读里最重要的是能**一眼划出句子主干（主谓宾 / 主系表）**，并把长定语、长状语准确归位。

**2. 补语和状语容易混淆怎么办？**
看删掉它以后意思是否残缺、对象指向是谁：修饰**动作本身**怎么发生的是状语（*He runs fast.*）；补充说明**宾语或主语变成了什么状态**的是补语（*It makes the app fast.*）。

## 相关阅读

- [英语笔记开篇](/blog/english-basic.html)
- [英语句子](/blog/english-sentence.html)
