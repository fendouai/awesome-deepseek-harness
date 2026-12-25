---
title: "dsh-taskbridge"
description: "面向 Codex、Antigravity 与 Claude Code 的安全隔离派工插件：DeepSeek Harness 在可复用隔离工作区中放手编码与测试（未验收前源仓零污染，审完封存 diff 再经 Git 三方并入），大中型项目实测节省 76%–85% 宿主模型费用，支持后台零轮询静默长等与三宿主独立认证回环通道。"
keywords: "dsh-taskbridge, developer, integration, coding, git, deepseek harness, dsh, codex, antigravity, claude-code, mcp"
---
# dsh-taskbridge

> ⭐ **6** · ✅ 活跃 · 集成

| | | | |
|---|---|---|---|
| 类型 | 集成 | 分类 | 开发者工具 |
| 星数 | ⭐ 6 | 状态 | ✅ 活跃 |
| 作者 | [ranranyya](https://github.com/ranranyya) | 更新时间 | 2026-12-25 |

## 一句话介绍

> 面向 Codex、Antigravity 与 Claude Code 的安全隔离派工插件：DeepSeek Harness 在可复用隔离工作区中放手编码与测试（源仓零污染、审完才经 Git 三方并入），大中型项目实测节省 76%–85% 宿主模型费用，支持三宿主一键接入与零轮询静默长等。

## 详细介绍

DSH TaskBridge（`v2.0.0`）通过 9 个有界 MCP 工具与每宿主独立认证的私有回环端口，将 **Codex**、**Antigravity** 与 **Claude Code** 一键接入本机 **DeepSeek Harness（DSH）**，全面兼容 DSH `0.3.x`。

默认采用 `isolated` 隔离工作区模式：任务前将授权源仓（含未提交草稿）以不可变快照封存进 `store.git`，执行期间不触碰源仓工作树与 Git 索引；仅在宿主分页审阅封存 diff 与实测报告并调用 `delegate_review(accepted)` 后，才经 Git 三方合并安全写回。在真实开源大中型项目实测中可节省 **76%–85%** 宿主模型费用，并支持最长 60 分钟后台零轮询静默等待。

## 🔗 链接

- [GitHub 仓库](https://github.com/ranranyya/dsh-taskbridge)
- [完整 README](https://github.com/ranranyya/dsh-taskbridge#readme)
- [返回dsh-taskbridge所在分类](../integrations.md)
