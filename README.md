# codex-plugin-init-matt-engineering-discipline

这是 `init-matt-engineering-discipline` 的独立分发仓库。

它的目标很单一：给 Codex 提供单技能粒度的 marketplace 安装入口，用于初始化通用仓库工程脚手架。

## 能力

安装后可用 `init-matt-engineering-discipline` 初始化当前 repo：

- 安装 Matt Pocock skills
- 生成中文优先的 `AGENTS.md`、`CONTEXT.md`、`docs/agents/` 协作资产
- 配置 GitHub Issues / labels / milestone / PR template / CI workflow
- 内置 `worktree-agent-coordination`，让 branch、worktree、Codex task 的执行隔离最终收敛到 PR / CI / review
- 保持脚手架领域中立，不预置法律、财务、医疗、ERP 等业务语境

## Codex 安装

添加这个单技能 marketplace：

```bash
codex plugin marketplace add suengx/codex-plugin-init-matt-engineering-discipline
```

如果已经添加过，升级到最新版：

```bash
codex plugin marketplace upgrade suengx-init-matt-engineering-discipline
```

然后完全重启 Codex，在插件/市场界面按需安装或启用 `init-matt-engineering-discipline`。

启用后，新 thread 中可以说：

```text
用 init-matt-engineering-discipline 初始化当前仓库。
```

也可以更具体：

```text
用 init-matt-engineering-discipline 初始化当前 repo，创建私有 GitHub 仓库，配置 labels、issue templates、PR template 和 CI。
```

## 个人 skill 与插件 skill 重复

如果你本机已经有个人 skill：

```text
~/.codex/skills/init-matt-engineering-discipline
```

同时又从本插件安装了同名 skill，那么 Codex 可能在不同来源中同时发现同名能力。实际 UI 可能去重显示，也可能按来源显示；agent 运行时也不应依赖某个隐含优先级。

建议：

1. 安装插件前，不要先删除个人 skill，避免中间不可用。
2. 插件安装并在新 thread 验证可用后，删除或停用个人 skill，保留插件来源作为唯一分发入口。
3. 如果你仍在开发这个 skill，保留源码仓或个人 skill；如果只是消费，保留插件版本即可。

## 仓库结构

- `.agents/plugins/marketplace.json`：只暴露一个 plugin 的 marketplace
- `plugins/init-matt-engineering-discipline/`：插件本体和 skill 适配层

## 源码仓库

统一开发仓库在：

- [suengx/codex-skills](https://github.com/suengx/codex-skills)
