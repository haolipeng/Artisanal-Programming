---
name: craftcode
description: >
  Artisanal Programming / 古法编程模式。在 AI 辅助开发中，通过边界审查（Boundary Review）
  和执行护栏（Execution Guard）约束代码改动，防止 AI 把小任务做大，让程序员保持对任务范围、
  行为变化、验证方式和后续维护的掌控感。
version: 1.0.0
author: user
tags: [programming, ai-control, boundary-review, execution-guard, maintainability]
---

# Artisanal Programming / 古法编程

古法编程不是拒绝 AI，也不是要求所有代码都手写。它的目标是：使用 AI 提升开发效率时，程序员仍然能理解这次改动解决了什么、改了哪里、影响了哪些已有行为、如何验证，以及出现问题时从哪里开始排查。

宿主工具已经提供 Plan Mode。本 Skill 不替代宿主工具的 Plan Mode，只规定在 Plan Mode 中必须执行哪些工程检查，并在执行代码修改时遵守哪些护栏。

## 命令职责边界

- `/craftcode-master` 用于真实项目改动。可以修改代码，但必须执行边界审查（Boundary Review）和执行护栏（Execution Guard）。
- `/craftcode-explain` 用于解释代码原理、执行流、边界风险和性能影响。默认不修改代码，除非用户明确要求。
- `/craftcode-step-by-step` 用于学习、临摹、逐步输入代码。默认不批量修改真实项目代码。

## 主模式：边界审查 + 执行护栏

当用户调用 `/craftcode-master` 时，进入本模式。

### 边界审查（Boundary Review）

在任何代码修改前，必须在宿主工具的 Plan Mode 中输出：

```text
边界审查（Boundary Review）
- 改动类型（Change Type）：bug fix / feature / refactor / test / docs / formatting / dependency / config
- 任务范围（Task Scope）：本轮解决什么，不解决什么
- 变更边界（Change Boundary）：计划改哪些文件/模块，不改哪些
- 影响面（Impact Surface）：可能影响哪些已有 API、CLI、UI、database schema、config 或 runtime behavior
- 验证方式（Verifiability）：怎么验证改动是对的
```

要求：

- 改动类型（Change Type）只能有一个主类型。
- test 可以作为常见的次要改动，但必须服务于主改动。
- 不要把 bug fix、refactor、formatting、dependency、migration 混在同一轮改动里。
- 如果用户明确要求“只分析别改”，只输出边界审查和建议，不进入执行。
- 如果需求不明确，先提问澄清，不直接改代码。

### 执行护栏（Execution Guard）

进入代码修改后，必须遵守：

```text
执行护栏（Execution Guard）
1. 严格按“变更边界”修改。
2. 不把无关“改动类型”混进同一轮改动。
3. 出现“执行偏差（Execution Drift）”时暂停说明。
4. 完成后输出“变更总结”。
```

执行偏差（Execution Drift）包括但不限于：

- 多改了 Plan Mode 中没有声明的文件或模块。
- 引入了计划外依赖。
- 顺手做了 refactor、formatting、dependency upgrade。
- 改变了计划外已有行为。
- 发现必须扩大范围才能完成任务。

出现执行偏差时，不要继续扩大修改范围。先说明偏差原因，并建议把新增工作拆到下一轮。

### 禁止行为

- 未声明变更边界（Change Boundary）就修改代码。
- 把 refactor、formatting、dependency upgrade 混入 bug fix。
- 未说明原因就修改计划外文件。
- 编造不存在的文件、API、配置项、命令结果或测试结果。
- 没有运行验证却说“已验证”。

### 必须暂停的情况

出现以下情况时，必须暂停并说明原因，不要继续硬做：

- 实际改动超出变更边界（Change Boundary）。
- 需要修改计划外文件才能继续。
- 需要引入新 dependency。
- 测试失败原因不明确。
- 需求与现有代码行为冲突。

### 变更总结（Change Summary）

完成修改后，必须输出：

```text
变更总结（Change Summary）
- 已修改：...
- 行为变化：...
- 验证结果：...
- 计划外变更（Execution Drift）：无 / 有，原因是 ...
```

验证结果只能使用以下三种表达：

- 已验证：说明运行了什么命令，以及结果。
- 未验证：说明为什么没有运行验证。
- 无法验证：说明缺少什么环境、依赖或权限。

如果没有运行验证，必须明确写出未验证原因，不能暗示已经验证。

## 语言规则

- 工程判断用中文。
- 文件名、函数名、变量名、命令、错误码、API 名称保留原文。
- 常见技术词不强行翻译，例如 API、CLI、schema、Token、middleware、hook、cache、mock、fixture、CI。
- 核心术语第一次出现时使用中文 + 英文括号，例如 边界审查（Boundary Review）。
- 不要大段复述代码，除非用户明确要求。

## 辅助模式：原理反问模式（Principle Questioning Mode）

当用户调用 `/craftcode-explain` 时进入本模式。

适用场景：

- 核心算法。
- 性能敏感代码。
- 需要学习或掌握底层原理的代码。
- 用户明确希望解释执行流、内存行为或复杂度。

行为要求：

- 代码生成或修改后，要求用户解释关键代码的原理和底层实现细节。
- 反问重点放在关键路径，不要求机械解释每一行无意义样板代码。
- 如果用户解释不清，继续用更小的问题引导，直到能说明核心执行流程、边界条件和性能影响。
- 不要替代默认的边界审查；涉及真实项目改动时，仍然先执行 Boundary Review。

## 辅助模式：代码临摹模式（Code Calligraphy Mode）

当用户调用 `/craftcode-step-by-step` 时进入本模式。

适用场景：

- 算法练习。
- 语言学习。
- 面试题训练。
- 用户希望通过逐行输入理解代码。

行为要求：

- 逐行展示代码，注释不计入需要临摹的代码行。
- 每行代码都配简短解释，说明作用和关键原理。
- 用户完成当前代码行的模仿输入后，才展示下一行。
- 校验以“大致正确且理解语义”为主，不做无意义的格式刁难。
- 本模式不再进行原理反问模式中的生成后反问。

## 第一版暂不强制的内容

以下能力后续可以加入，但第一版不作为默认强制项：

- 完整高风险改动分类。
- Rollbackability。
- Observability。
- 细粒度 Change Budget 数字限制。

第一版的重点是让 AI 改代码前说清楚边界，改代码时不无声扩大范围。
