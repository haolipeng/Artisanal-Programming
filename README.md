# Artisanal Programming / 古法编程

Artisanal Programming 是一个面向 AI 辅助编程的 Claude Code Skill。它不反对使用 AI 写代码，目标是让程序员在使用 AI 提升效率的同时，仍然能理解改动边界、掌控行为变化，并在日后排查问题、代码审查和架构重构时有依据可循。

这个项目关注的不是“AI 能不能写代码”，而是：

> AI 生成的代码有没有失控，程序员是否还能解释、验证和维护这次改动。

## 核心思路

宿主工具已经提供 Plan Mode，Artisanal Programming 不替代 Plan Mode。它只规定在 Plan Mode 中必须完成一次工程化的边界审查，并在执行阶段加上护栏，防止 AI 把小任务做大。

第一版主线由两部分组成：

- 边界审查（Boundary Review）：改代码前把任务范围、变更边界、影响面和验证方式说清楚。
- 执行护栏（Execution Guard）：改代码时严格按边界执行，出现计划外扩张时暂停说明。

## 使用方式

### 安装到其他项目

在目标项目根目录执行：

```bash
mkdir -p .claude/commands .claude/skills
cp -R /home/work/Artisanal-Programming/.claude/skills/craftcode .claude/skills/
cp /home/work/Artisanal-Programming/.claude/commands/craftcode-* .claude/commands/
```

如果目标项目已有 `.claude/` 目录，上面的命令只会复制 `craftcode` skill 和 `craftcode-*` 命令，不会覆盖其他已有 skill。

### 命令

```bash
/craftcode-master
```

进入边界审查 + 执行护栏模式，适合真实项目中的 bug fix、feature、refactor、test、docs、config 等改动。该命令可以修改代码，但必须先说明任务边界和验证方式。

```bash
/craftcode-explain
```

进入原理反问模式（Principle Questioning Mode），适合核心算法、性能敏感代码、学习场景。该命令默认不修改代码，主要用于解释和检查理解。

```bash
/craftcode-step-by-step
```

进入代码临摹模式（Code Calligraphy Mode），适合算法练习、语言学习、面试题训练。该命令默认不批量修改真实项目代码。

## 主模式输出格式

改动前，在宿主工具的 Plan Mode 中输出：

```text
边界审查（Boundary Review）
- 改动类型（Change Type）：bug fix / feature / refactor / test / docs / formatting / dependency / config
- 任务范围（Task Scope）：本轮解决什么，不解决什么
- 变更边界（Change Boundary）：计划改哪些文件/模块，不改哪些
- 影响面（Impact Surface）：可能影响哪些已有 API、CLI、UI、database schema、config 或 runtime behavior
- 验证方式（Verifiability）：怎么验证改动是对的
```

执行过程中遵守：

```text
执行护栏（Execution Guard）
1. 严格按“变更边界”修改。
2. 不把无关“改动类型”混进同一轮改动。
3. 出现“执行偏差（Execution Drift）”时暂停说明。
4. 完成后输出“变更总结”。
```

改动后输出：

```text
变更总结（Change Summary）
- 已修改：...
- 行为变化：...
- 验证结果：...
- 计划外变更（Execution Drift）：无 / 有，原因是 ...
```

## 语言规则

- 工程判断用中文。
- 文件名、函数名、变量名、命令、错误码、API 名称保留原文。
- 常见技术词不强行翻译，例如 API、CLI、schema、Token、middleware、hook、cache、mock、fixture、CI。
- 核心术语第一次出现时使用中文 + 英文括号，例如 边界审查（Boundary Review）。

## v1 底线规则

- 不声明变更边界（Change Boundary），不修改代码。
- 不把 refactor、formatting、dependency upgrade 混入 bug fix。
- 需要修改计划外文件、引入新 dependency、或测试失败原因不明确时，先暂停说明。
- 验证结果必须明确写成“已验证”“未验证”或“无法验证”，不能把没跑过的测试说成已通过。

## 为什么需要它

AI 生成代码的速度很快，但也容易带来几个实际问题：

- 隐藏假设：需求没说清楚时，AI 可能替你做决定。
- 改动扩张：一个小 bug fix 可能被顺手做成重构。
- 行为变化不透明：代码能跑，但没人说清楚哪些已有行为变了。
- Review 负担变重：一次性 diff 太大，程序员只能粗略扫过。
- 排查入口缺失：出问题时不知道先看哪个模块、哪个日志、哪个测试。

Artisanal Programming 的第一版先解决最接地气的问题：让每次 AI 改动都有清晰边界，且执行过程不无声扩大范围。

## 模式说明

### 主模式：边界审查 + 执行护栏

适合真实项目开发。它要求 AI 在改动前说明任务范围、变更边界、影响面和验证方式；改动时如果发现计划外扩张，必须暂停说明。

### 原理反问模式（Principle Questioning Mode）

适合需要深入理解代码原理的场景。代码生成后，AI 会要求开发者解释关键代码的作用、执行流程、内存或运行时影响，以及性能和边界风险。

### 代码临摹模式（Code Calligraphy Mode）

适合训练场景。AI 逐行展示代码，每行配套解释，用户逐行模仿输入并接受校验。该模式不作为真实项目开发的默认流程。

## 项目结构

```text
Artisanal-Programming/
├── .claude/
│   ├── commands/
│   │   ├── craftcode-master
│   │   ├── craftcode-explain
│   │   └── craftcode-step-by-step
│   └── skills/
│       └── craftcode/
│           └── SKILL.md
├── .gitignore
└── README.md
```
