# Endgame 2026 · ChiChess

> A Chinese chess adjudication engine prototype built entirely with native Axure RP — no JavaScript, no external scripts. Just dynamic panels, variables, and conditional interactions.

[🎮 Play Online](https://chichess.guochi.org) · [📖 Project Archive](https://github.com/Axure-Guo/ChiChess)

<img width="1200" height="675" alt="专题封面B6-1200x675" src="https://github.com/user-attachments/assets/5f9ecffa-a630-42ee-a72b-18f15d2c26c1" />

## What It Is

ChiChess is neither a web game nor a chess app. It is a deep simulation — inside a severely constrained tool — of a real board's physical feel and the competitive state of an endgame: move legality, check and forced response, captures, undo, perpetual-check loss, timeout and stalemate adjudication, all driven by native Axure interactions.

It is a separate direction from ChiTank by the same author: ChiTank explores **continuous real-time simulation** (multi-entity parallelism, collision, time-slice scheduling), while ChiChess explores **discrete-game adjudication** (turn pipeline, board snapshot rollback, rule enforcement). The two are independent — no iteration, no comparison.

## Highlights

- **Full rule set**: all seven piece types (rook / horse / cannon / elephant / advisor / king / pawn), with check, forced response and illegal-move rebound.
- **Nine terminal conditions**: capture the king / timeout / resignation / draw offer / perpetual-check loss / 120 moves without capture / 300-move cap / pause escape / rematch — a closed judgment chain.
- **Concurrency defense**: anchor snapshot isolation, single-writer discipline (only the move core writes the board), a WORM global ledger, the Grab lock, a 1ms wait and a spinning silence window — frantic clicking cannot pollute state.
- **18-core engine**: 11 instantiated cores with distinct duties (triage / specialist / screening / pharmacy / adjudication). "18 cores" is a rhetorical figure: a core is a slice of time that must own the board exclusively — carved by timing, not by feature count.
- **Undo**: snapshot + named-chain, 3 times per side, within a 5-second window.
- **Dual-track**: portrait two-player face-to-face play on iPad, landscape solo endgame study on PC/Pad; automatic device detection with a manual escape hatch.
- **Data foundation**: a 90-cell MapStr collision map, sharing the FEN letter system.

## Engineering Status (Model 1 complete, 2026-11-24)

| Dimension | Status |
|---|---|
| Rule layer | 7 / 7 complete, all verified |
| Terminal system | Nine sources installed; judgment chain closed, no open holes |
| Engine scale | 11 instantiated cores, ~18 cores (rhetorical) |
| Global variables | 53 substantive variables (initial budget ≤30 exceeded; retrospective in a separate archive) |
| Methodology | F101–F107, seven articles |

Model 2 (started 2026-11-25): landscape · solo · endgame study · axial symmetry.

## Release v1.0

- **Version**: v1.0
- **Release date**: 2026-11-24
- **SHA256**: `38baa2af46b3a7ab0844df691a96422b35de15505fbbcef97d67768265a37bb4`

The Axure source file (.rp) is not publicly distributed. The SHA256 above is the fingerprint of that source file (826,048 bytes), used as a time anchor.

## Methodology (F Series)

Seven articles on how this was built, cross-published on Zhihu / Juejin / CSDN / Woshipm:

| No. | Topic |
|---|---|
| F101 | From 32 events to one core: high cohesion and low coupling in Axure |
| F102 | Hand-building a high-concurrency, pollution-proof architecture in constrained Axure |
| F103 | High-concurrency pollution protection and double-buffering isolation |
| F104 | Five physical addressing models in Axure |
| F105 | Call boundaries: unidirectional dependency, listener feedback and this-ification |
| F106 | Keeping the timeline and user actions from stepping on each other |
| F107 | Prototype usability for the second audience: the internal team and the outsider button group |

## Source Code

This repository publishes project documentation and methodology; the Axure source file (.rp) is not public.

## Author & License

Chi Guo · [guochi.org](https://www.guochi.org)

© 2026 Free for personal study; commercial use requires a license. Gameplay and rules pay homage to the Chinese chess category.

Questions, commercial licensing and collaboration: live@aymi.cn (subject: "ChiChess").

---

# 残局 2026 · ChiChess

> 纯 **Axure RP 原生**实现的中国象棋裁判引擎原型。不写一行 JavaScript，不嵌入任何外部脚本——全部依赖 Axure 的动态面板、中继器、变量与条件交互。

[🎮 在线体验](https://chichess.guochi.org) · [📖 项目档案](https://github.com/Axure-Guo/ChiChess)

## 这是什么

ChiChess 不是网页游戏，也不是象棋 App。它是一次在 Axure 这个受限工具里，对真实棋盘物理触感与「残局」竞技状态的深度模拟：从走子合法性判定、将军与强制应将、吃子、悔棋，到长将判负、超时、困毙等九种终局裁决，全部由 Axure 原生交互驱动。

它与同一作者的 ChiTank 是两条独立方向：ChiTank 走**连续实时仿真**（多实体并行、碰撞、时间切片调度），ChiChess 走**离散博弈裁判**（回合流水线、盘面快照回溯、棋规判罚）。二者无迭代、无对照关系。

## 核心能力

- **完整棋规**：車馬炮象士將兵 7 类走法全部实现，含将军、强制应将、送将弹回
- **九源终局**：擒王 / 超时 / 认输 / 提和 / 长将判负 / 120 步无吃子 / 300 步总步数 / 暂停逃生门 / 再来一局，判定链闭环
- **并发防护**：锚点快照隔离、写者唯一（盘面只有落子一个写者）、WORM 只写一次全局账本、Grab 锁 + 1ms 等待 + 自旋静默窗，狂点不污染状态
- **18 核引擎**：11 个实例化 Core 的职责分工（导医 / 大夫 / 体检科 / 药房 / 裁决所等）。「18 核」是修辞——一个核 = 一段必须独占盘面、不能被插队的时间，由时序切出，而非按功能数出来
- **悔棋**：快照 + 点名链，每方 3 次、5 秒窗口
- **双轨制**：竖屏双人面对面实战（iPad）、横屏单人残局推演（PC/Pad），设备识别自动切换 + 手动逃生门
- **数据底座**：MapStr 90 位碰撞图，与 FEN 字母体系同源

## 工程状态（Model 1 收官，2026-11-24）

| 维度 | 状态 |
|---|---|
| Rule 层 | 7 / 7 完成，全部实测通过 |
| 终局体系 | 九源齐装，判定链闭环无待补 |
| 引擎规模 | 11 个 Core，约 18 核（修辞） |
| 全局变量 | 53 个实质变量（立项红线 ≤30 已突破，复盘另档） |
| 方法论 | F101–F107 七篇成文 |

Model 2（2026-11-25 启动）方向：横屏 · 单人 · 残局推演 · 轴对称。

## 版本 v1.0

- **版本**：v1.0
- **完成日期**：2026-11-24
- **SHA256**：`38baa2af46b3a7ab0844df691a96422b35de15505fbbcef97d67768265a37bb4`

源文件（.rp）暂不公开上传。上述 SHA256 哈希值为该 .rp 源文件（826,048 字节）的指纹，用于时间锚定。

## 方法论文章（F 系列）

拆解本项目如何做到的七篇文章，知乎 / 掘金 / CSDN / 人人都是产品经理同步发布：

| 篇 | 主题 |
|---|---|
| F101 | 从 32 个事件到 1 个核心：Axure 中的高内聚与低耦合 |
| F102 | 在 Axure 受限环境中，手搓一套高并发与防污染架构 |
| F103 | 高并发防污染与双缓冲隔离架构 |
| F104 | Axure 的 5 种物理寻址模型 |
| F105 | 调用边界——单向依赖、监听回流与 this 化 |
| F106 | 时间轴与用户操作如何互不踩踏 |
| F107 | 面向第二受众的原型易用性——内部团队与局外按钮组 |

## 关于源码

本仓库公开项目说明与方法论，**Axure 源文件（.rp）暂不公开**。

## 作者与版权

郭池 · [guochi.org](https://www.guochi.org)

© 2026 个人学习用途免费；商用需授权。玩法与规则致敬中国象棋品类。

交流、商用授权与合作：live@aymi.cn（邮件主题请注明 "ChiChess"）。
