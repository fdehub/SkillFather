# 🧩 SkillFather（从一句话想法到可验收 Agent Skill 的元技能）

一个面向 AI Coding Agent 的极简单文件元技能（Meta-Skill），秉持**「产品经理主导规则定义与独立评审分离机制」**：**只给一句话想法，AI 通过结构化采访协助你厘清业务规则、触发边界与合规红线，产出完整技能规格（Skill PRD）与全套流程图、制作可点击交互沙盒原型、设计渐进式披露架构与可溯源验收清单，再由「技能作者」与「冷启动独立评审者」分离完成编写、盲测与安装交付。**

SkillFather turns a one-line idea into a production-ready, independently evaluated Agent Skill — putting product-manager-led rule definition in your hands while separating Skill authoring from cold-start evaluation.

> 本仓库遵循跨平台通用的 Agent Skills `SKILL.md` 规范，单文件自包含、零外部脚本依赖，不绑定特定编码工具或模型。工作流设计与工程化验收机制启发自 [fdehub/idea-to-dev](https://github.com/fdehub/idea-to-dev)。

[Skill 指令入口](SKILL.md) · [MIT 许可证](LICENSE) · [反馈问题](https://github.com/fdehub/SkillFather/issues)

---

## 核心特性

1. **极简单文件，拿走即用**
   - 核心 Skill 仅包含唯一文件 [SKILL.md](SKILL.md)（共 **365 行**），将作者/独立评审提示词等全部自包含在内且严格控制在 500 行精简预算内，复制单个文件或克隆仓库即可直接生效。
2. **产品经理主导规则定义，先定基线再动笔**
   - 严格按 **场景与边界采访 → 技能规格说明（Skill PRD）→ 触发/主流程/能力/状态图 → 交互沙盒试跑原型 → 技能包架构与渐进式披露设计 → 验收清单与测试集 → 作者编写 & 独立评审验收 → 交付与安装** 推进（Step 0–Step 8）。
   - 每个阶段均由产品经理 / 业务负责人主导定义规则并对 AI 草稿做「删、留、改」，确认基线后记入 `docs/决策记录.md`，跨会话可随时断点续做。
3. **写前先「试跑」：单文件交互沙盒原型**
   - 在真正写目标 Skill 指令之前，先产出单文件可点击的 `prototype/index.html`，内置 4 个交互视图：
     - **触发雷达模拟器**：点击正例 / 反例 / 边界 Prompt，直观验证是否触发、命中依据与预计上下文负载；
     - **端到端对话走查**：步进式回放 AI 采访决策卡、阶段确认与最终交付体验；
     - **异常与红线演练**：模拟缺材料强行补全、跳过人工门禁等诱导场景，验证拦截与降级效果；
     - **产出物样张预览**：提前预览目标 Skill 最终输出的成品结构与排版风格。
4. **独立评审分离机制，杜绝「自写自通」**
   - **技能作者（`author`）**：负责编写并完善目标 `skill/<skill-name>/`，自测通过后只能改 `implemented: true`，严禁修改 `passes`、`review.md`、`evals/triggers.json` 或 `evals/fixtures/`。
   - **独立评审者（`evaluator`）**：必须在**全新冷启动会话**中验证（不信任 `progress.md` 作者自述，仅凭 `SKILL.md` 实测），执行触发盲测、冷启动走查、脚本异常处理与 3 条回归抽查后才可标 `passes: true`，且严禁修改 `skill/` 下任何文件；每轮完成后通过 `git diff --stat` 核对改动边界。
5. **清晰的负向触发边界**
   - 在 YAML frontmatter 的 `description` 中内置 5 条明确排除条件，避免与现有工作流（改已有 Skill、配 Agent 人设、写一次性文档/脚本、开发完整软件、装第三方插件）互相抢触发。

---

## 仓库结构

```text
SkillFather/
├── SKILL.md     # Skill 主指令文件（唯一核心文件，365 行，name: skill-father）
├── README.md    # 本说明文档
├── LICENSE      # MIT 开源许可证
└── .gitignore   # 本地密钥与临时日志排除规则
```

---

## 安装与使用

### 方式一：安装到支持 Agent Skills 的 AI 客户端

> 提示：安装后请**新开一个会话**以加载 `skill-father`。如果目标目录已存在，请先检查其中内容再覆盖。

- **Antigravity**：克隆到全局配置目录（对所有项目生效）或单个项目的 `.agents/skills/` 下：

  ```powershell
  # Windows PowerShell 示例（全局）
  New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\skills" | Out-Null
  git clone https://github.com/fdehub/SkillFather.git "$env:USERPROFILE\.gemini\config\skills\skill-father"
  ```

- **Claude Code**：克隆到 `~/.claude/skills/skill-father/`（或项目 `.claude/skills/skill-father/`）：

  ```bash
  mkdir -p ~/.claude/skills
  git clone https://github.com/fdehub/SkillFather.git ~/.claude/skills/skill-father
  ```

- **Codex**：克隆到 `~/.codex/skills/skill-father/`：

  ```bash
  mkdir -p ~/.codex/skills
  git clone https://github.com/fdehub/SkillFather.git ~/.codex/skills/skill-father
  ```

- **Cursor 及其他兼容 `SKILL.md` 的客户端**：将 `skill-father/SKILL.md` 放入对应工具的 skills 发现目录即可。

### 方式二：直接在对话中引用
在任意 AI 编程对话中指定读取本仓库的 [SKILL.md](SKILL.md)，并说明你想做的 Skill 主题即可。

### 触发示例
安装完成后，在新会话中输入类似话术即可启动：
- `/skill-father 帮我做一个标书编写与合规审查的 skill`
- `从想法到 skill：先采访我再设计并验收一个代码安全审计 skill`
- `用 SkillFather 做一个自动整理周报并输出结构化表格的 skill`

---

## 运行后会生成什么

为防止过程设计稿与评审日志污染最终产物，开发工作区（`<skill-short-name>-workspace/`）与可安装成品目录 `skill/<skill-name>/` 严格隔离：

```text
<skill-short-name>-workspace/
├── docs/
│   ├── 00_采访记录.md              # 场景与边界采访问答记录及理解摘要
│   ├── 01_技能规格说明.md          # 正式 Skill PRD（触发矩阵、步骤规格、护栏红线）
│   ├── 02_触发与主流程图.md        # Mermaid 触发判定、门禁与异常降级流程图
│   ├── 03_能力与文件结构图.md      # 能力域 → 文件归属 → 优先级映射图
│   ├── 04_阶段状态图.md            # （可选）多阶段状态流转图
│   ├── 05_技能架构与规范.md        # 渐进式披露预算、AI vs 脚本边界、跨平台与测评规范
│   ├── 决策记录.md                 # 各阶段用户基线确认记录（用于断点续做）
│   └── diagrams.html               # 汇总渲染全部 Mermaid 图表的单文件页面
├── prototype/
│   └── index.html                  # 单文件交互沙盒原型（4 大互动测试视图）
├── evals/
│   ├── triggers.json               # 触发测试集（正例、反例、边界用例）
│   └── fixtures/                   # （按需）供独立评审者冷启动实测的示例材料
├── skill_checklist.json            # 唯一验收真相来源（JSON）
├── AGENTS.md                       # 作者撰写规范与双角色权限操作手册
├── PROMPT.md / VERIFY_PROMPT.md    # 技能作者 / 独立评审者每轮固定提示词
├── progress.md / review.md         # 作者交接日志 / 独立评审判定与证据记录
├── init.ps1 / init.sh              # 5 项静态门禁校验脚本（结构/YAML/断链/语法/占位符）
└── skill/                          # ✅ 最终干净的可安装成品（安装时只复制这一层）
    └── <skill-name>/
        ├── SKILL.md
        ├── references/             # （按需）领域知识、细则、检查清单
        ├── scripts/                # （按需）确定性校验与处理脚本
        ├── templates/              # （按需）输出骨架模板
        └── examples/               # （按需）正反例示范
```

---

## 适用边界与使用注意

### 什么时候不要触发本 Skill
- 修改、优化或重构**已存在的 Skill**（如调指令、改标题、改零星文案）→ 请直接编辑或走已有 Skill 迭代流程；
- 创建或配置 **AI 角色 / Agent 人设、系统提示词、工具集或知识库** → 属于 Agent 构建而非 Skill 封装；
- 只需**一次性脚本、单次调研报告或普通文档** → 不需要可安装、可复用且带验收体系的 Skill 包装；
- 开发**完整软件应用或网站产品** → 请使用 `idea-to-dev`；
- 仅仅想**安装、启用或排查第三方已有插件 / Skill**。

### 运行说明
- 本仓库提供的是 AI 工作流指令，上面展示的工作区文件由 AI 在执行过程中按阶段生成，并非预先内置的空项目。
- 若当前运行环境缺少独立子会话或某项脚本解释器能力，AI 会在对应步骤如实标注「未执行」并提供等价的手动验收指引。

---

## 许可证与贡献

本项目采用 [MIT 许可证](LICENSE)，允许自由使用、修改与再分发，分发时请保留版权与许可声明。

欢迎提交 Issue 或 Pull Request！反馈问题时请附带所用 AI 客户端、触发提示词、预期行为与实际表现，并注意移除私人数据或凭据。改进本工作流时，请保留以下三项核心不变量：
1. **产品经理主导的分阶段规则基线确认**（写前先定边界、出图并试跑原型）；
2. **渐进式披露与可溯源清单**（交付 Skill 主文件精简，验收条目可逐条追查来源）；
3. **作者与独立评审彻底隔离**（冷启动盲测、不轻信交接自述、角色改动边界清晰）。
