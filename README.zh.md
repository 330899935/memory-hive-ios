# 记忆蜂巢 iOS 版

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**「记忆蜂巢」的手机端。** 在手机上随手记一句，手机与电脑在同一网络时同步回你自己那台蜂巢。
**记忆住在 Mac 上，手机只是走进来的一扇门。** 没有自己的蜂巢，这个 App 就是一本做得挺讲究的笔记本。

<p align="center">
  <a href="https://apps.apple.com/app/id6816318170"><b>⬇︎ iPhone / iPad 手机端 —— 免费</b></a>
  &nbsp;·&nbsp;
  <a href="https://apps.apple.com/app/id6806992983"><b>⬇︎ 记忆蜂巢 Mac 版</b></a>
</p>
<p align="center"><sub><a href="README.md">English →</a></sub></p>

<p align="center">
  <img src="docs/screenshots/01-tentacle.png" width="190" alt="记忆蜂巢 —— 你的记忆列表">
  <img src="docs/screenshots/02-save.png" width="190" alt="接住一个念头">
  <img src="docs/screenshots/03-ask.png" width="190" alt="问自己的蜂巢">
</p>
<p align="center"><sub>iOS 端 —— 界面渲染图，非真机截屏。</sub></p>

---

## 本仓库里有什么

**▶ 今天就能跑的 —— [`tools/hive-import`](tools/hive-import)**

零依赖的 Python 命令行：把你的笔记转成蜂巢的导入格式，可选直接送进去。无埋点、无遥测，
密钥不落盘。这是本仓库里唯一能直接用的部分。

```bash
python3 tools/hive-import/hive-import.py convert ~/my-notes --dry-run
```

**📖 参考代码 —— [`Sources/`](Sources)**

iOS App 的界面与工具层：视图与导航、设计系统（主题 / 图标 / 动效 / 触感）、媒体选择器、
简体中文与英文双语。22 个 Swift 文件。

⚠️ **实话实说：** `Sources/` 是抽出来的模块子集，发布出来是给人**读**的，不是给人**构建**的。
Xcode 工程不在本仓库里，所以 `xcodebuild` 无法用这棵树产出可运行的 App。要跑真东西，请用上面的 App Store 链接。

## 本仓库里**没有**什么

🔒 闭源 —— 连接手机与蜂巢的那一层：

- 设备**配对**（二维码握手与一次性配对码）
- **凭证**存储与设备端钥匙串封装
- 设备与你的蜂巢之间的**握手 / 授权**
- **隐私仓边界** —— PIN 派生密钥包装（Argon2id）、AES-256 落盘，以及把私有仓对云端 agent 封死的规则

这些保持闭源，是为了让安全边界不至于被人 fork 之后悄悄改弱。

**其余部分是开源的。** 记忆引擎本身 —— 纯 SQLite 存储与词法检索 —— 以 MIT 协议公开：
[`memory-hive-mcp`](https://github.com/330899935/memory-hive-mcp) 的 `src/hive_mcp/store.py`。

## 产品文档在哪

MCP 服务端、它的引擎、六个工具、`HIVE_MODE` 以及各项限制，**只在一处**说明，
这样只需要维护一份、不会各写各的：

→ **[`memory-hive-mcp` README](https://github.com/330899935/memory-hive-mcp)** · [PyPI](https://pypi.org/project/memory-hive-mcp/)

## 许可

**MIT 协议** —— 见 [LICENSE](LICENSE)。

## 联系

问题与反馈：[开 issue](https://github.com/330899935/memory-hive-ios/issues)。
