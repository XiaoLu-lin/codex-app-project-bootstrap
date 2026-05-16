---
name: codex-app-project-bootstrap
description: Use when initializing a new project or onboarding an existing repository into Codex App with collaboration rules, project structure, documentation skeletons, and App-aware workflow setup.
---

# Codex App Project Bootstrap

## Overview

本 skill 用于在 Codex App 中初始化一个新项目，或把一个已有仓库接入 Codex 的协作规范体系。

它的目标不是替代框架脚手架，而是建立一套清晰、可持续维护的项目协作骨架，包括：
- 仓库规则骨架
- 文档骨架
- 可选的项目级 skill 骨架
- OpenSpec / Superpowers 接入入口
- 基础验证与防跑偏检查

它适合做“把项目准备好给 Codex 长期使用”，不适合直接承担业务开发。

## When to Use

在以下场景使用：
- 新仓库刚创建，准备接入 Codex App
- 老仓库第一次补 Codex 规则体系
- 需要建立 `AGENTS.md`、`.codex/skills/`、`docs/`、`openspec/` 等协作骨架

以下场景不要使用：
- 单纯生成业务代码
- 单纯安装某个前后端框架脚手架
- 仓库已经有成熟协作规范，只想做局部微调
- 只是补一个小文档或改一条规则

## Hard Gates

- 不得把框架脚手架生成和 Codex 协作初始化混成同一个任务。
- 不得在未判断项目形态前批量创建规则文件或 skill。
- 不得把 Codex App 专属能力写死进仓库级长期规则。
- 不得同时在 `AGENTS.md`、项目文档和 skill 本体里维护同一份详细流程。
- OpenSpec 相关目录和 `openspec-*` skills 优先通过官方安装与初始化流程生成，不要手工伪造一套近似结构。
- OpenSpec 与 Superpowers 的编排 skill 如果是自定义封装，必须明确安装位置与验证方式，不能只写设计不写落位。

## External Sources

本 skill 涉及的外部来源默认包括：

- OpenSpec GitHub：
  `https://github.com/Fission-AI/OpenSpec`
- Superpowers GitHub：
  `https://github.com/obra/superpowers`
- OpenSpec + Superpowers 编排 skill GitHub：
  `https://github.com/XiaoLu-lin/openspec-superpowers-orchestrator`

如果后续要在新电脑或新环境里做初始化，默认先以这些来源作为安装与验证依据。

## Step 0: Detect Bootstrap Mode

先判断当前任务是否真的是“项目初始化”。

至少确认以下信号：
- 仓库是空仓库或近似空仓库
- 缺少 `AGENTS.md`
- 缺少 `README.md`
- 缺少 `.codex/skills/`
- 缺少 `docs/` 或 `openspec/` 基础目录
- 用户明确表达了“初始化”“搭骨架”“接入 Codex”之类诉求

如果当前仓库已经有成熟协作体系，不要把普通维护误判为 bootstrap。

## Step 1: Identify Project Shape

在创建任何骨架前，先识别项目形态。

至少识别：
- 项目类型：前端 / 后端 / 全栈 / monorepo / 工具库 / 文档仓库
- 主要技术栈：Vue / React / Next / Nuxt / Spring Boot / Node / Python 等
- 包管理方式：pnpm / npm / yarn / Maven / Gradle / uv / pip 等
- 是否已有既定目录结构
- 是否准备采用 OpenSpec + Superpowers 工作流

这一阶段的输出至少应包括：
- 项目形态判断
- 目录层级判断
- 是否需要包级 `AGENTS.md`
- 是否需要 `openspec/`
- 是否需要项目级 `.codex/skills/`

如果项目形态不清楚，先做澄清，不要直接生成一套想当然的骨架。

## Step 2: Choose Bootstrap Scope

根据项目成熟度，判断本次初始化范围：
- `minimal`
- `standard`
- `workflow-enabled`

默认判断：
- `minimal`：只补最基本的 `README.md`、根 `AGENTS.md` 和少量结构说明
- `standard`：建立协作规则、文档骨架、目录职责说明
- `workflow-enabled`：在 `standard` 基础上接入 OpenSpec / Superpowers 工作流入口

如果用户没有明确要求，优先选择足够用但不过度生成的范围。

## Step 3: Create Collaboration Skeleton

建立项目的最小协作骨架。

按需创建或整理：
- 根 `AGENTS.md`
- 必要的子目录 `AGENTS.md`
- `README.md`
- `docs/`
- `scripts/`
- `.gitignore`

设计原则：
- 根 `AGENTS.md` 只放长期有效规则
- 更细规则下沉到更近的目录
- 不把一次性任务背景写进长期规则
- 不把详细流程正文塞进根 `AGENTS.md`

如果是 monorepo，要先划清：
- 根规则负责什么
- 包级规则负责什么

## Step 3.5: Install Orchestrator Skill

如果仓库需要一个自定义的 OpenSpec + Superpowers 编排 skill，必须显式安装它，而不是只在文档里提到它的名字。

默认安装策略：
- 先检查全局通用 skill 目录
- 如果不存在，默认安装到全局 `~/.codex/skills/<skill-name>/SKILL.md`
- 只有在明确是项目特有流程时，才放到项目内 `.codex/skills/<skill-name>/SKILL.md`

默认检查路径：
- 全局目录：`~/.codex/skills/<skill-name>/SKILL.md`
- 项目目录：`.codex/skills/<skill-name>/SKILL.md`

以 `openspec-superpowers-orchestrator` 为例：
- 全局安装路径：
  `~/.codex/skills/openspec-superpowers-orchestrator/SKILL.md`
- 项目安装路径：
  `.codex/skills/openspec-superpowers-orchestrator/SKILL.md`

默认原则：
- 跨项目复用的 skill 优先全局安装
- 项目特有流程才放项目内
- 同名 skill 不要同时在全局和项目里长期并存，避免双份维护

推荐顺序：
1. 检查 `~/.codex/skills/openspec-superpowers-orchestrator/SKILL.md` 是否存在
2. 如果已存在，优先复用这一份
3. 如果不存在，创建目录并安装到全局 `~/.codex/skills/openspec-superpowers-orchestrator/SKILL.md`
4. 只有在用户明确要求项目内定制时，才改为安装到 `.codex/skills/openspec-superpowers-orchestrator/SKILL.md`

对于一台新电脑，默认做法不是让用户自己猜安装位置，而是：
- 先检查全局 skill 目录
- 没有就帮他安装到全局通用 skill 目录
- 再验证新会话是否可见

`openspec-superpowers-orchestrator` 的默认来源仓库：
- GitHub: `https://github.com/XiaoLu-lin/openspec-superpowers-orchestrator`

默认安装步骤：
1. 检查全局路径是否已存在：
   - `~/.codex/skills/openspec-superpowers-orchestrator/SKILL.md`
2. 如果不存在，从 GitHub 获取该 skill 内容
3. 安装到：
   - `~/.codex/skills/openspec-superpowers-orchestrator/SKILL.md`
4. 重新开始一个新会话，确认 Codex 能看到该 skill

默认安装目标路径：
- 目录：`~/.codex/skills/openspec-superpowers-orchestrator/`
- 文件：`~/.codex/skills/openspec-superpowers-orchestrator/SKILL.md`

如果需要显式说明来源，不要只写 skill 名称，至少同时给出：
- GitHub 仓库地址
- 安装目标路径
- 安装后验证方式

安装后至少验证：
- skill 文件真实存在于目标路径
- 新会话中能看到该 skill
- `AGENTS.md` 或仓库规则引用的是当前生效的那一份

如果 skill 还没有真正落到 `~/.codex/skills` 或 `.codex/skills`，就不要声称“项目已经接入这套编排层”。

## Step 4: Create Workflow Skeleton

如果项目准备启用 OpenSpec / Superpowers，不要先手工搭目录，而是先分别按它们各自的官方方式接入。

接入原则：
- OpenSpec 作为 CLI / 仓库初始化工具接入
- Superpowers 作为 Codex plugin / skills framework 接入
- 两者安装与验证方式不同，不要混为一体

OpenSpec 推荐顺序：
1. 检查 Node.js 版本是否满足 OpenSpec 当前要求
2. 安装 OpenSpec CLI
3. 在项目目录执行 OpenSpec 初始化
4. 针对 Codex 场景使用 `openspec init --tools codex`

OpenSpec 推荐命令：
- `node --version`
- `npm install -g @fission-ai/openspec@latest`
- `openspec init --tools codex`

如需后续补 profile 或同步模板，可再按官方方式执行：
- `openspec config profile`
- `openspec update`

Superpowers 推荐顺序：
1. 检查当前 Codex 会话是否已能看到 `superpowers:*` skills
2. 如果不可见，按 Codex 官方安装方式接入 Superpowers
3. 安装完成后重新验证核心 skills 是否已可用

Superpowers 在 Codex 中的官方安装入口：
- 告诉 Codex：
  `Fetch and follow instructions from https://raw.githubusercontent.com/obra/superpowers/refs/heads/main/.codex/INSTALL.md`

初始化前至少确认：
- 当前环境可用 `node` 与 `npm`
- 项目目录就是目标仓库根目录
- 用户确实准备在这个仓库接入 OpenSpec

当前已知的官方前提：
- Node.js 版本应满足 OpenSpec 当前要求
- OpenSpec 通过 npm 全局安装
- Codex 场景应显式指定 `--tools codex`
- Superpowers 在 Codex 中以 plugin / skills 形态接入，而不是项目依赖

初始化后应预期获得：
- `openspec/`
- `openspec/changes/`
- `openspec/changes/archive/`
- `openspec/config.yaml`
- 由 OpenSpec 为 Codex 投递的项目级 `openspec-*` skills

同时明确：
- 仓库级 `AGENTS.md` 只保留长期入口原则
- 详细工作流优先放在 skill
- 不要在初始化阶段复制一整套重复文档

如果官方初始化已经生成所需结构，不要再手工重建一套相似目录。

## Step 5: Create Skill Skeleton

OpenSpec 初始化完成后，不要马上手工创建一批项目级 skill，先验证官方初始化是否已经把 Codex 需要的内容正确投递到位。

至少验证：
- `.codex/skills/openspec-explore/SKILL.md`
- `.codex/skills/openspec-propose/SKILL.md`
- `.codex/skills/openspec-apply-change/SKILL.md`
- `.codex/skills/openspec-archive-change/SKILL.md`

如环境使用全局 prompt 目录，还应检查：
- `$CODEX_HOME/prompts/` 或 `~/.codex/prompts/` 下的 OpenSpec prompts 是否已生成

同时验证 Superpowers 核心 skills 是否可见，例如：
- `superpowers:brainstorming`
- `superpowers:writing-plans`
- `superpowers:test-driven-development`
- `superpowers:requesting-code-review`
- `superpowers:verification-before-completion`

如果 Superpowers skills 不可见：
- 先按官方 Codex 安装入口补装
- 再重新检查可见性
- 不要假设运行环境天然自带

只有在以下情况下，才继续创建额外项目级 skill：
- 仓库有明确的领域特有流程
- 全局 skill 无法覆盖本地需求
- 需要稳定封装项目专属动作

默认策略：
- 先验证官方投递结果
- 优先复用全局 skill
- 项目级 skill 保持少而精
- 不要把 OpenSpec 官方已生成的 skill 再手工重复造一遍

## Step 6: Create Project Docs

建立最小文档骨架，让人和 Codex 都能快速理解项目。

按需创建或完善：
- `README.md`
- 目录职责说明
- 本地启动说明
- 开发命令说明
- 环境变量说明
- 如果启用 OpenSpec，则补工作流入口说明

文档目标：
- 解释项目是什么
- 解释如何启动
- 解释目录怎么分工
- 解释协作规范在哪里

不要在初始化阶段写过多未来可能快速过时的“宏大文档”。

## Step 7: App-Aware Setup

这是 Codex App 场景下的额外检查步骤。

至少确认：
- 全局或项目级 skill 是否能被发现
- 当前项目规则路径是否清晰
- 是否存在会让 App 会话误判的重复事实来源
- 是否需要额外连接器或插件支持

只在说明或检查层使用 App 语境，不要把这些内容硬写进仓库级长期规则。

App 专属内容通常包括：
- 可视化预览能力
- 自动化或线程相关能力
- 插件/连接器可见性
- App directive 级行为

这些只应作为运行环境说明，不应成为项目硬规范。

## Step 8: Verify Bootstrap Result

初始化完成后必须验证。

至少检查：
- 关键文件是否已创建
- 根规则与包规则是否分层清晰
- `AGENTS.md` 是否只保留长期规则
- skill 是否只承载详细流程或封装动作
- 没有多个文件重复维护同一套详细流程
- README、规则、目录结构之间没有明显冲突

如果启用了 OpenSpec / Superpowers，还应确认：
- 工作流目录完整
- 入口规则清晰
- 全局 skill 与项目级 skill 不冲突
- OpenSpec 官方初始化结果与仓库现状一致
- Superpowers 核心 skills 在当前 Codex 会话中可用
- 自定义 orchestrator skill 已安装到正确层级且可见

## Common Failure Modes

### 失败模式：把项目初始化做成脚手架生成器

症状：
- 一上来就开始生成业务代码或框架代码

纠正方式：
- 先区分“技术栈脚手架”与“Codex 协作初始化”
- 先搭协作骨架，再做业务实现

### 失败模式：在 `AGENTS.md` 里写太多详细流程

症状：
- 根规则文件变成第二份流程手册

纠正方式：
- `AGENTS.md` 只保留长期规则
- 详细流程下沉到 skill

### 失败模式：初始化时创建过多项目级 skill

症状：
- 刚接入 Codex 就生成很多局部 skill

纠正方式：
- 先验证 OpenSpec 官方已生成的 `openspec-*` skills
- 优先复用全局 skill
- 只保留真正项目特有的 skill

### 失败模式：手工搭了一套假 OpenSpec 目录

症状：
- 没有走官方初始化，却手工创建了看起来类似 OpenSpec 的目录和 skill

纠正方式：
- 回到官方安装与初始化流程
- 以 OpenSpec CLI 的生成结果为准
- 再在其基础上补项目特有内容

### 失败模式：把 Superpowers 当成项目依赖安装

症状：
- 试图在项目里用 npm、pip 或其他包管理器安装 Superpowers

纠正方式：
- 明确 Superpowers 在 Codex 中是 plugin / skills framework
- 按 Codex 官方安装入口接入
- 安装后以 `superpowers:*` skills 可见性作为验证标准

### 失败模式：把 App 专属能力写进仓库硬规则

症状：
- 项目规则中出现明显依赖 Codex App 的细节

纠正方式：
- 仓库规则只写 App / CLI 通用规范
- App 能力只保留在运行环境说明或 skill 检查里

### 失败模式：多个文件重复维护同一份流程

症状：
- `AGENTS.md`、README、skill、说明文档同时写一整套工作流

纠正方式：
- 明确单一事实来源
- 根规则只保留入口原则
- 详细流程只保留一份

### 失败模式：skill 只设计了内容，但没有真正安装

症状：
- 文档里写了 orchestrator skill 名称
- 但 `~/.codex/skills/` 或 `.codex/skills/` 下并没有对应 `SKILL.md`

纠正方式：
- 先把 skill 落到正确目录
- 再验证会话中是否可见
- 最后再让 `AGENTS.md` 或项目规则引用它

## Quick Reference

| 场景 | 正确动作 |
|---|---|
| 新仓库接入 Codex | 先判断 bootstrap scope，再建协作骨架 |
| 老仓库首次补规范 | 先识别现有结构，再最小补齐规则与文档 |
| 要接入 OpenSpec / Superpowers | 建 workflow skeleton，但保持最小可用 |
| 想建项目级 skill | 先判断全局 skill 是否已足够 |
| 初始化完成准备交付 | 先做 bootstrap verification，再结束 |
