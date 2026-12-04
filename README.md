# Endgame 2026 · ChiChess

> A Chinese chess endgame prototype built with Axure RP. All original, zero images.

[🎮 Play Online](https://chichess.guochi.org) · [📖 Project Archive](https://github.com/Axure-Guo/ChiChess)

## About

- **Title**: Endgame 2026
- **Brand**: ChiChess (Chi's Chess)
- **Author**: Chi Guo ([www.guochi.org](https://www.guochi.org))
- **Completed**: 2026-12
- **Version**: v1.0
- **SHA256**: `（待填：本地源文件压缩包指纹，用于时间锚定）`

## Technical Highlights

- **All Original**: No image assets; visuals are built entirely from Axure native widgets or Emoji.
- **18 "Cores"**: The board's time is carved into 18 mutually exclusive "cores" — a slice of time that must own the board exclusively — overturning four default assumptions about "concurrency" in a no-code environment.
- **Concurrency Lock**: Snapshot isolation + a WORM (write-once) global ledger + a spinning silence window. Frantic clicking cannot freeze, corrupt or ghost the board.
- **Piece Memory**: Each of the 32 pieces carries its own state; private double-buffering was vetoed by Axure's physics and replaced by the WORM global ledger.
- **Auditable Captured-Pieces Pool**: Geometry instead of lists — mask width equals captured count, auditable at a glance.
- **More Easter Eggs to Discover**.

## Note

The source file (.rp) and its archive are not publicly uploaded yet. The SHA256 hash above is the fingerprint of the local source archive, used for timestamp anchoring.

## License

See the rights statement inside the DEMO page.

## Contact

Feel free to discuss, ask questions, or share your thoughts in GitHub Discussions.
For commercial licensing, collaboration, or other inquiries, please contact:

- **Email:** live@aymi.cn
- **Please include:** "ChiChess" in the subject line.


# 残局 2026 · ChiChess

> 一个用 Axure RP 做的中国象棋残局原型。全原创，零图片。

[🎮 在线体验](https://chichess.guochi.org) · [📖 项目档案](https://github.com/Axure-Guo/ChiChess)

## 简介

- **作品名称**：残局 2026（Endgame 2026）
- **品牌**：ChiChess（池·棋）
- **作者**：郭池（[www.guochi.org](https://www.guochi.org)）
- **完成日期**：2026-12
- **版本**：v1.0
- **SHA256**：`（待填）`

## 技术亮点

- 全原创：无图片资源，视觉基于 Axure 原生控件或 Emoji
- 18 个「核」：按「必须独占盘面、不能被插入的时间片」切出 18 个核，推翻了无代码环境下关于「并发」的四个默认假设
- 并发锁：锚点快照隔离 + WORM 只写一次全局账本 + 自旋静默窗，狂点不卡死、不出乱码、不留残影
- 棋子记忆：32 颗棋子各自持有状态；私有双缓冲被 Axure 物理限制否决后，以 WORM 全局账本破局
- 天然可对账的吃子池：用几何（蒙层宽度）替代列表，宽度即数量，一眼可查
- 还有更多彩蛋可以被探索

## 说明

源文件（.rp）及其压缩包暂未公开上传。上述 SHA256 哈希值为本地源文件压缩包的指纹，用于时间锚定。

## 权利声明

详见 [DEMO 页面](https://chichess.guochi.org) 内的权利声明。

## 联系与交流

欢迎在 [GitHub Discussions](https://github.com/Axure-Guo/ChiChess/discussions) 中讨论、提问或分享你的想法。
如需商用授权、合作或其他事宜，请联系：

- **邮箱 / Email:** live@aymi.cn
- **邮件主题请注明 / Please include:** "ChiChess 交流" / "ChiChess License"
