---
title: "dsh-taskbridge"
description: "Safe, isolated AI delegation for Codex, Antigravity and Claude Code: DeepSeek Harness codes and tests in reusable isolated workspaces (zero source-repo pollution until you review the sealed diff and three-way merge), cutting host model costs by 76%–85% on medium-to-large projects with zero-polling waits and per-host private authenticated ports."
keywords: "dsh-taskbridge, developer, integration, coding, git, deepseek harness, dsh, codex, antigravity, claude-code, mcp"
---
# dsh-taskbridge

> ⭐ **6** · ✅ active · integration

| | | | |
|---|---|---|---|
| Type | integration | Category | Developer tools |
| Stars | ⭐ 6 | Status | ✅ active |
| Author | [ranranyya](https://github.com/ranranyya) | Updated | 2026-12-25 |

## One-liner

> Safe, isolated AI delegation for Codex, Antigravity and Claude Code: DeepSeek Harness codes and tests in reusable isolated workspaces (zero source-repo pollution until reviewed and three-way merged), cutting host model costs by 76%–85% on medium-to-large projects with zero-polling waits.

## About

DSH TaskBridge (`v2.0.0`) connects **Codex**, **Antigravity**, and **Claude Code** to local **DeepSeek Harness (DSH)** over 9 bounded MCP tools and per-host private authenticated loopback ports (compatible with DSH `0.3.x`).

By default, tasks run in reusable isolated workspaces backed by immutable `store.git` snapshots so your source checkout and Git index stay untouched until your host reviews the paged sealed diff and test report and calls `delegate_review(accepted)` to apply changes via conflict-safe Git three-way merge. Benchmarked on medium-to-large real open-source projects, it cuts host flagship model costs by **76%–85%** with up to 60-minute zero-polling waits.

## 🔗 Links

- [GitHub Repository](https://github.com/ranranyya/dsh-taskbridge)
- [Full README](https://github.com/ranranyya/dsh-taskbridge#readme)
- [Back to the MCP & Integrations list](../integrations.md)
