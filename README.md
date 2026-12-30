# dsh-qq-chat-preset

[![Version](https://img.shields.io/badge/version-0.1.0-blue?style=flat-square)](package.json)
[![DSH](https://img.shields.io/badge/DSH-plugin-6B5BFF?style=flat-square)](https://github.com/deepseek-ai)
[![GitHub](https://img.shields.io/badge/GitHub-LaoBiDeng321%2Fdsh--qq--chat--preset-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/LaoBiDeng321/dsh-qq-chat-preset)
[![License: MITNC-1.1](https://img.shields.io/badge/License-MITNC--1.1-red.svg)](LICENSE)

`dsh-qq-chat-preset` 是 [dsh-qq](https://github.com/LaoBiDeng321/dsh-qq) 的可选配套预设。安装后，DSH 会多出一个 **QQ Chat**（预设 ID：`qq-chat`）Agent 预设，供 QQ 机器人会话使用。

## 它解决什么

`dsh-qq` 的工具通过宿主原生 `tools.register` 注册。DSH 默认预设带有 PTC 工具链，模型调用插件工具时会经过 `run_code` 派发和 PTC 模式的二次注入，导致工具结果和图片重复进入上下文。QQ Chat 预设：

- 不安装 `tool-registry-ptc`，让插件工具走原生直连，工具结果只注入一份。
- 去掉 QQ 聊天不需要的 shell、子代理、计划模式等工具，只保留文件、搜索、联网、时间与压缩相关插件。
- 附带一段简短的 QQ 聊天基础提示，可按需自行修改。

## 安装

先安装 [dsh-qq](https://github.com/LaoBiDeng321/dsh-qq)，再安装本预设：

```bash
dsh plugin --profile <profile> add github:LaoBiDeng321/dsh-qq-chat-preset
```

DSH 桌面版也可以在 **插件 → 添加插件** 中填入：

```text
github:LaoBiDeng321/dsh-qq-chat-preset
```

安装后重启或重新启用插件。`dsh-qq` 在创建 QQ 会话时会自动挂载 `qq-chat` 预设；如果没有安装本预设，`dsh-qq` 会退回宿主默认预设，机器人仍可运行。

> 已经开的 QQ 会话可能仍沿用旧预设；新开一条会话，或等宿主重新加载会话后即可生效。

## 内容

- `package.json`：DSH bundle 声明。
- `cordis.patch.yml`：注册 `preset-qq-chat`（`@deepseek-ai/dsh-agent-preset`，预设 ID `qq-chat`），包含精简后的工具插件与助手行为规范。

## 依赖

- [DeepSeek Harness](https://github.com/deepseek-ai)
- [dsh-qq](https://github.com/LaoBiDeng321/dsh-qq)

本包本身没有运行时依赖。

## 许可

本项目采用 [MIT + No Capture License (MITNC-1.1)](LICENSE)：向非排除主体授予 MIT 式的使用、修改与分发权利；对训练公开第三方作品后对公众限制研究、却对内部模型保留无限制，或只向特定群体开放前沿能力的 AI 实验室及其关联方、代理与产品，不授予任何权利。衍生作品须保留同样的条款。

完整条款见 [LICENSE](LICENSE)，许可原文来自 [the-shop/mitnc](https://github.com/the-shop/mitnc)。
