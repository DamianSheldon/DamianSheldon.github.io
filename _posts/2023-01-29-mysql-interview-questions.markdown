---
layout: post
title: "MySQL Interview Questions"
date: 2023-01-29 13:57:18 +0800
last_modified_at: 2026-12-29 20:00:00 +0800
comments: true
published: true
categories: [Backend]
keywords: MySQL 面试题, InnoDB, B+Tree 索引, 回表, 覆盖索引, 最左前缀, 事务隔离级别, MVCC, 间隙锁, EXPLAIN, Redo Log, Binlog, 主从复制
description: "系统整理 MySQL 高频面试题，涵盖 InnoDB B+Tree 索引、聚簇索引与回表、索引失效场景、事务 ACID 与隔离级别、MVCC、行锁/间隙锁/临键锁、EXPLAIN 调优、Redo/Undo/Binlog 日志以及主从复制原理。"
---

本文整理了后端面试中最高频的 MySQL（以 InnoDB 为主）核心问题，覆盖**索引、事务与隔离级别、MVCC、锁机制、执行计划调优、日志体系与主从复制**，每道题尽量先给结论，再补关键原理。

<!-- more -->

## 1. MySQL 索引的底层数据结构是什么？

> Most MySQL indexes (`PRIMARY KEY`, `UNIQUE`, `INDEX`, and `FULLTEXT`) are stored in B-trees.

在 InnoDB 中，普通索引和主键索引底层采用的是 **B+Tree**（官方文档中常统称为 B-tree 索引）：

- **非叶子节点**只存储索引键和子节点指针，不存储行数据，因此单个数据页（默认 16KB）能存更多键，树高通常只有 **3～4 层**，百万至千万级数据仅需少数几次磁盘 I/O。
- **所有数据记录**都存放在**叶子节点**，且叶子节点之间通过**双向链表**相连，非常适合**范围查询（`BETWEEN`、`<`、`>`、`ORDER BY`）**。

## 2. 聚簇索引、二级索引、回表与覆盖索引是什么？

- **聚簇索引（Clustered Index）**：InnoDB 的主键索引，叶子节点直接存放整行数据；一张表只能有一个聚簇索引。
- **二级索引（Secondary Index / 非聚簇索引）**：叶子节点存放索引列的值和对应的**主键值**。
- **回表**：先查二级索引拿到主键值，再回到聚簇索引查出整行记录的过程。
- **覆盖索引（Covering Index）**：查询所需的所有字段都已经包含在所用索引的叶子节点中，不需要回表（`EXPLAIN` 的 `Extra` 列会出现 `Using index`）。
- **索引下推（ICP）**：在遍历二级索引时，把能够用索引列判断的 `WHERE` 条件提前在存储引擎层过滤，减少无效回表次数。

## 3. 创建索引的注意事项有哪些？

- 选择区分度高、经常出现在 `WHERE`、`JOIN`、`ORDER BY`、`GROUP BY` 中的字段创建索引。
- 被频繁更新的字段慎重建立索引，避免每次写入都要维护多棵 B+Tree。
- 尽可能考虑建立**联合索引**而不是一堆单列索引，利用最左前缀和覆盖索引减少回表。
- 避免冗余索引（例如已经有 `(a, b)`，通常无需再单独建 `(a)`）。
- 较长的字符串列可以考虑使用**前缀索引**，降低索引页占用。
- 定期检查并清理长期未使用的索引。

## 4. 如何避免复合索引失效？

- 查询条件遵守**最左前缀原则**（对于联合索引 `(a, b, c)`，条件从 `a` 开始连续匹配才能充分利用索引；遇到范围查询 `>` / `<` 时，其右侧列通常无法再用于索引定位）。
- 不要在索引列上做**计算、函数调用或显式/隐式类型转换**（例如 `WHERE YEAR(created_at) = 2026`、字符串列传数字）。
- 尽量避免使用 `SELECT *`，按需查列以便命中覆盖索引。
- 避免以通配符 `%` 开头的模糊查询（如 `LIKE '%abc'`）；如需全文检索可考虑倒排索引/Elasticsearch。
- 谨慎使用 `OR`：如果 `OR` 前后存在未建索引的列，优化器可能放弃索引改走全表扫描。
- 注意 `!=`、`NOT IN`、`IS NOT NULL` 在区分度低或返回比例较高时，优化器可能认为全表扫描更快。

## 5. 事务的四大特性（ACID）与常见并发问题？

- **Atomicity（原子性）**：事务中的操作要么全部成功，要么全部回滚（由 **Undo Log** 保障）。
- **Consistency（一致性）**：事务前后数据库保持业务和约束层面的合法状态。
- **Isolation（隔离性）**：并发事务之间互不干扰（由**锁 + MVCC** 保障）。
- **Durability（持久性）**：事务提交后修改永久生效（由 **Redo Log** 保障）。

并发事务可能带来的三类读问题：

- **脏读（Dirty Read）**：一个事务读到了另一个事务**尚未提交**的数据。
- **不可重复读（Non-Repeatable Read）**：同一事务内两次读取**同一行**，因其他事务提交了更新导致结果不同。
- **幻读（Phantom Read）**：同一事务内两次执行相同的**范围查询**，因其他事务插入或删除了数据导致结果集行数不同。

## 6. MySQL 默认的隔离级别是什么？四级对比

> The default isolation level is `REPEATABLE READ` (RR).

| 隔离级别 | 脏读 | 不可重复读 | 幻读 |
| --- | --- | --- | --- |
| Read Uncommitted（读未提交） | 可能 | 可能 | 可能 |
| Read Committed（读已提交，RC） | 不会 | 可能 | 可能 |
| **Repeatable Read（可重复读，RR，默认）** | 不会 | 不会 | 快照读基本避免；当前读靠间隙锁/临键锁防止 |
| Serializable（串行化） | 不会 | 不会 | 不会 |

## 7. 什么是 MVCC？它是怎么实现的？

**MVCC（Multi-Version Concurrency Control，多版本并发控制）**通过维护数据的历史版本，让**普通 `SELECT`（快照读）无需加锁**就能与写事务并发执行，从而极大提升读写并发性能。

InnoDB 的 MVCC 核心依赖三样东西：

1. **隐藏列**：`DB_TRX_ID`（最近修改该行的事务 ID）、`DB_ROLL_PTR`（指向 Undo Log 的回滚指针）。
2. **Undo Log 版本链**：每次修改记录都会把旧版本写入 Undo Log，通过 `DB_ROLL_PTR` 串成链表。
3. **ReadView（一致性视图）**：判断版本链中哪个版本对当前事务可见。

**RC 和 RR 的关键区别**就在 ReadView 的生成时机：

- **RC**：**每次**执行 `SELECT` 都会重新生成一个新的 ReadView，所以能看到其他事务最新提交的结果。
- **RR**：只在事务内**第一次**执行 `SELECT` 时生成一个 ReadView 并一直复用，从而实现可重复读。

## 8. InnoDB 有哪些常见锁？

按锁的粒度与范围划分：

- **共享锁（S 锁）与排他锁（X 锁）**：多个事务可同时持有 S 锁，但 X 锁与其他任何 S/X 锁互斥。
- **记录锁（Record Lock）**：锁住索引中的单条记录。
- **间隙锁（Gap Lock）**：锁住索引记录之间的“间隙”（左开右开），防止其他事务在该区间插入数据，主要在 RR 级别生效。
- **临键锁（Next-Key Lock）**：`Record Lock + Gap Lock`（左开右闭），是 InnoDB 在 RR 级别下默认的行锁算法，用来解决当前读的幻读问题。
- **意向锁（IS / IX）**：表级锁，用于快速判断表内是否存在行锁，避免加表锁时逐行检查。

> 提醒：InnoDB 行锁是加在**索引**上的。如果更新条件没有命中索引，可能会退化为锁住大量记录甚至全表范围，引发严重阻塞和死锁。

## 9. `EXPLAIN` 执行计划重点看哪些字段？

排查慢 SQL 时，`EXPLAIN` 最核心的 5 个字段：

- **`type`**（访问类型，从优到差）：`system` / `const` > `eq_ref` > `ref` > `range` > `index` > `ALL`（全表扫描）。线上高频查询至少应优化到 `range` 或 `ref`。
- **`key` / `possible_keys`**：实际选中的索引 vs 候选索引。
- **`rows`**：优化器预估需要扫描的行数。
- **`Extra`**：
  - `Using index`：命中覆盖索引（好信号）。
  - `Using index condition`：使用了索引下推（好信号）。
  - `Using filesort`：无法直接利用索引顺序排序，需要额外排序。
  - `Using temporary`：创建了临时表（常见于复杂 `GROUP BY` / `DISTINCT`，通常需要优化）。

## 10. Redo Log、Undo Log 和 Binlog 的区别？

| 日志类型 | 所属层 | 作用 | 写入方式 |
| --- | --- | --- | --- |
| **Redo Log** | InnoDB 存储引擎层 | 崩溃恢复（保证持久性），记录“物理页改了什么” | 固定大小循环写 |
| **Undo Log** | InnoDB 存储引擎层 | 事务回滚与 MVCC 历史版本链，记录逻辑反向操作 | 随事务分配与回收 |
| **Binlog** | MySQL Server 层 | 主从复制、数据恢复与审计，记录“逻辑操作” | 追加写，可按文件滚动 |

**两阶段提交（2PC）**：为了保证 Redo Log 和 Binlog 的状态一致，事务提交时先把 Redo Log 标记为 `prepare`，再写入 Binlog，最后将 Redo Log 标记为 `commit`，从而避免主从数据不一致或崩溃恢复丢数据。

## 11. MySQL 主从复制的原理是什么？

经典异步主从复制分为 **3 个核心线程**：

1. **主库 Binlog Dump 线程**：将主库已写入的 Binlog 事件推送给从库。
2. **从库 I/O 线程**：接收主库 Binlog 并顺序写入从库本地的 **Relay Log（中继日志）**。
3. **从库 SQL 线程**：读取 Relay Log 并重放事件，使从库数据与主库保持同步。

常见扩展方案包括**半同步复制**（主库至少等待一个从库收到并落盘 Relay Log 再返回成功，降低丢数据风险）和基于 **GTID** 的复制（更易于故障切换和定位同步位点）。

## 相关阅读

- [MySQL 使用笔记（二）](/blog/using-mysql-note-part-two.html)
- [MyBatis 面试题整理](/blog/mybatis-interview-questions.html)
- [Redis 面试题整理](/blog/redis-interview-questions.html)
