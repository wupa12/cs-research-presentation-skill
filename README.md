# CS Research Presentation Skill

面向计算机科学、人工智能、计算机技术与软件工程研究生的科研演示文稿 Skill。它帮助 Codex 将论文、实验结果、代码、系统设计和研究计划组织成结构严谨、证据可追溯、适合现场讲解的学术汇报。

Skill 名称：`cs-research-presentation`

GitHub 仓库：`cs-research-presentation-skill`

## 为什么需要这个 Skill

普通 PPT 生成往往只解决“把文字放进幻灯片”的问题，科研汇报还需要同时处理：

- 研究问题、技术缺口、方法、证据与结论之间的论证关系；
- 算法、模型架构、软件系统、实验对比和消融分析的专业表达；
- 数据集、基线、指标、实验条件和引用的可追溯性；
- 组会、开题、中期、论文解读和毕业答辩之间不同的汇报目标；
- 投影可读性、讲述节奏、演讲备注、附录和答辩问题准备；
- 对缺失材料保持诚实，避免编造实验结果、引用或方法细节。

这个 Skill 将以上要求组织成一套可重复执行的科研演示工作流。

## 核心能力

| 能力 | 说明 |
| --- | --- |
| 科研叙事设计 | 用“问题—缺口—方法—证据—意义”组织主线 |
| 多类汇报适配 | 支持组会、论文解读、开题、中期、学术报告和毕业答辩 |
| 计算机专业表达 | 针对 AI 模型、算法、软件系统、软件工程实证研究和基准实验提供规则 |
| 逐页规划 | 为每页指定结论式标题、内容、视觉证据、来源、备注目的和讲述时间 |
| 证据管理 | 区分已验证事实、作者主张、研究者贡献、推断与缺失信息 |
| 技术视觉选择 | 根据推理需求选择架构图、流程、伪代码、公式、图表、表格或错误案例 |
| 答辩准备 | 将推导、超参数、消融、失败案例和高概率问题放入附录 |
| 质量验收 | 检查科学严谨性、技术正确性、版式可读性、渲染错误和时长 |

## 支持的科研场景

### 组会或进展汇报

突出阶段目标、已完成工作、当前证据、异常结果、技术阻塞和需要讨论的决策，避免重复大量背景。

### 论文解读

围绕研究问题、核心机制、实验可信度、局限和可复现性展开，而不是逐章复述论文。

### 开题答辩

重点证明选题必要、研究问题明确、技术路线可行、预期贡献合理，并清楚区分“计划完成”和“已经完成”。

### 中期检查

将实际进展映射到原始目标和里程碑，展示阶段成果、计划偏差、风险及后续安排。

### 学术报告或会议演讲

围绕一个容易记住的核心贡献组织内容，把次要实验、完整相关工作和实现细节移到附录。

### 学位论文答辩

强调研究贡献归属、实验严谨性和结论边界，并准备数据集、公式、超参数、失败案例与威胁有效性等备用页。

## 适用的计算机研究内容

- 机器学习、深度学习、大语言模型、多模态和检索增强生成；
- 算法设计、复杂度分析、正确性说明和优化问题；
- 软件架构、分布式系统、云计算、数据库和网络系统；
- 软件工程实证研究、代码分析、开发者研究和测试技术；
- 数据集、基准评测、消融实验、鲁棒性、效率和错误分析；
- 代码实现、接口设计、部署拓扑和系统性能测量。

## 工作流程

```text
研究材料
   ↓
识别汇报类型、听众、目标与时长
   ↓
建立证据清单，标记已知、推断与缺失内容
   ↓
形成一句话科研主线
   ↓
设计逐页论证结构与视觉证据
   ↓
生成或修改 PPTX，并补充引用和演讲备注
   ↓
逐页渲染、技术复核、版式检查与时长校准
   ↓
交付最终文件与必要的缺失信息说明
```

## 平台兼容性

本仓库采用 `SKILL.md` + 可选资源目录的 Agent Skills 结构，可同时用于 Codex 和 Claude Code。

| 文件或目录 | Codex | Claude Code |
| --- | --- | --- |
| `SKILL.md` | 使用 | 使用 |
| `references/` | 使用 | 使用 |
| `agents/openai.yaml` | 用于 Codex/ChatGPT 界面元数据 | 忽略，不影响 Skill 执行 |
| `README.md` | 面向仓库使用者 | 面向仓库使用者 |

Skill 的通用工作流在两个平台保持一致；显式调用语法和安装目录不同。

## 在 Codex 中安装和使用

Codex 支持个人级和项目级 Skill。个人级 Skill 对本机用户的所有项目生效；项目级 Skill 适合随代码仓库共享。

### 个人级安装

Windows PowerShell：

```powershell
git clone https://github.com/wupa12/cs-research-presentation-skill.git "$HOME\.agents\skills\cs-research-presentation"
```

macOS 或 Linux：

```bash
git clone https://github.com/wupa12/cs-research-presentation-skill.git ~/.agents/skills/cs-research-presentation
```

### 项目级安装

在目标项目根目录执行：

```bash
git clone https://github.com/wupa12/cs-research-presentation-skill.git .agents/skills/cs-research-presentation
```

如果不希望把完整 Git 历史嵌套进项目，可以下载仓库源码，并将内容复制到 `.agents/skills/cs-research-presentation/`。

### 在 Codex 中调用

显式调用：

```text
使用 $cs-research-presentation，根据这篇论文制作一份12分钟中文组会汇报。
```

在 Codex CLI 或 IDE 扩展中，可以运行 `/skills` 查看已经发现的 Skills，也可以输入 `$` 选择 `cs-research-presentation`。

隐式调用：

```text
根据这篇论文制作一份面向计算机学院研究生的12分钟中文组会汇报，
重点解释方法、实验可信度和局限。
```

Codex 会根据 `SKILL.md` 中的 `description` 判断是否自动调用。Codex 通常会自动检测 Skill 变更；如果没有出现，重新启动 Codex。

## 在 Claude Code 中安装和使用

Claude Code 同样支持个人级和项目级 Skill。当前 Skill 的通用 frontmatter 只包含 `name` 和 `description`，可以直接被 Claude Code 识别。

### 个人级安装

Windows PowerShell：

```powershell
git clone https://github.com/wupa12/cs-research-presentation-skill.git "$HOME\.claude\skills\cs-research-presentation"
```

macOS 或 Linux：

```bash
git clone https://github.com/wupa12/cs-research-presentation-skill.git ~/.claude/skills/cs-research-presentation
```

### 项目级安装

在目标项目根目录执行：

```bash
git clone https://github.com/wupa12/cs-research-presentation-skill.git .claude/skills/cs-research-presentation
```

项目级目录可以提交到版本控制，让团队成员共同使用。安装目录中必须能够直接看到 `SKILL.md`，不要额外嵌套一层仓库目录。

### 在 Claude Code 中调用

显式调用：

```text
/cs-research-presentation 根据这篇论文制作一份12分钟中文组会汇报，
并标记当前材料中缺少的实验数据和引用。
```

隐式调用：

```text
请把我的开题报告整理成10分钟计算机专业硕士开题答辩PPT，
突出研究问题、技术路线、创新点、实验计划和风险。
```

Claude Code 会根据 Skill 的 `description` 自动判断是否调用。可以询问“当前有哪些 Skills？”确认安装结果，也可以直接输入 `/cs-research-presentation` 测试。

Claude Code 会监听已有 Skill 目录中的 `SKILL.md` 变更；如果会话启动时顶层 `skills` 目录尚不存在，创建后需要重新启动 Claude Code。

> 注意：本机 `~/.claude/skills/` 中的个人 Skill 不会自动进入 Claude 的远程云会话。远程使用时，应把 Skill 放入项目仓库的 `.claude/skills/`，或通过 Claude 支持的账户级 Skill/插件方式启用。

## 更新和卸载

进入安装目录后更新：

```bash
git pull --ff-only
```

卸载时删除对应的 Skill 目录即可。删除前确认目标是单个 Skill 目录，例如：

```text
~/.agents/skills/cs-research-presentation
~/.claude/skills/cs-research-presentation
```

## 使用示例

### 论文解读示例

```text
使用 $cs-research-presentation，把这篇关于 RAG 幻觉缓解的论文规划成一份
面向计算机学院研究生的15分钟组会汇报。重点解释核心方法、实验可信度、
局限和对我们课题的启发。先给逐页大纲，再生成 PPTX。
```

### 开题答辩示例

```text
使用 $cs-research-presentation，根据我的开题报告制作硕士开题答辩 PPT。
汇报时间10分钟，中文，突出研究问题、技术路线、创新点、实验计划和风险。
不要把预期结果写成已经完成的结果。
```

### 实验结果汇报示例

```text
使用 $cs-research-presentation，把这些 CSV 实验结果和训练日志整理成组会 PPT。
需要主结果、消融、效率和失败案例，并检查指标方向、数据集划分和基线公平性。
```

### 毕业答辩示例

```text
使用 $cs-research-presentation，检查并重构我的硕士论文答辩 PPT。
保留学校模板，汇报时间20分钟，强化贡献主线，并为可能的委员问题准备附录页。
```

## 建议提供的输入

输入越完整，生成结果越可靠。建议根据任务提供：

- 论文 PDF、学位论文、开题报告或研究笔记；
- 汇报类型、听众背景、语言和严格时长；
- 现有 PPTX、学校模板、字体或视觉规范；
- 实验表格、CSV、图像、日志和代码仓库；
- 数据集、基线、指标定义、硬件与软件环境；
- 希望重点解释、弱化或保留到附录的内容；
- 个人信息、课题组信息和引用格式要求。

如果材料不完整，Skill 会使用 `[需要实验结果]`、`[待确认引用]` 等标记保留缺口，而不是生成看似可信的虚构内容。

## 输出内容

根据请求和当前工具环境，可以输出：

- 科研主线与汇报策略；
- 逐页 PPT 大纲；
- 幻灯片文案和视觉建议；
- PPTX 演示文稿；
- 演讲备注与页面时间预算；
- 答辩备用页和潜在问题；
- 对已有 PPT 的科研逻辑、技术内容和版式审查结果。

当环境提供专门的演示文稿生成能力时，Skill 会要求遵循对应的 PPTX 实现、引用、渲染和溢出检查流程。

## 科研诚信与安全边界

Skill 明确要求：

- 不编造论文、引用、数据集、基线、指标和实验数字；
- 不把作者主张写成独立验证结论；
- 不把预期贡献或计划实验写成已经完成的成果；
- 不从单次实验或消融结果推导超出设计支持的因果结论；
- 区分训练、验证和测试，区分理论复杂度与实测性能；
- 对估计、模拟、推断和缺失信息进行明确标记；
- 不泄露密钥、个人数据、私有接口或未经授权的专有代码。

## 目录结构

```text
cs-research-presentation/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    ├── deck-types.md
    ├── cs-content-patterns.md
    └── quality-checklist.md
```

- `SKILL.md`：触发描述与核心执行流程。
- `agents/openai.yaml`：Codex 界面展示名称、简介和默认调用提示。
- `references/deck-types.md`：不同科研汇报类型的目标和结构。
- `references/cs-content-patterns.md`：计算机科研内容的专业表达规范。
- `references/quality-checklist.md`：科研、技术、视觉、PPTX 和讲述质量检查清单。

## 验证状态

当前版本已经通过：

- Skill YAML frontmatter 与命名规范校验；
- 引用文件与目录结构检查；
- 遗留占位符检查；
- 基于“RAG 幻觉缓解论文12分钟组会汇报”的独立场景测试。

独立测试能够正确控制页数和讲述时间，并在只有摘要级信息时保留实验数据、方法细节和引用缺口，没有补造结果。

## 相关标准与官方文档

- [OpenAI：Build skills](https://learn.chatgpt.com/docs/build-skills)
- [Anthropic：Extend Claude with skills](https://code.claude.com/docs/en/slash-commands)
- [Agent Skills 开放规范](https://agentskills.io/specification)

## 开发与校验

修改 Skill 后，可以使用 Codex `skill-creator` 自带的校验脚本检查结构：

```bash
python /path/to/skill-creator/scripts/quick_validate.py /path/to/cs-research-presentation
```

提交前建议同时检查：

1. `SKILL.md` 的触发描述是否覆盖新增场景；
2. 所有引用文件是否能从 `SKILL.md` 直接找到；
3. 是否存在 `TODO`、未解释占位符或重复说明；
4. 新增规则是否经过一个真实科研请求测试；
5. 是否引入了不必要的脚本、模板或大体积资源。

## 贡献建议

欢迎围绕以下方向改进：

- 不同学校或实验室的答辩模板适配；
- 更细分的 AI、系统、软件工程和人机交互汇报模式；
- 科研图表、公式、伪代码和系统图的可读性规范；
- 中文学术表达与中英双语演讲支持；
- 可复现性、统计检验和开放科学检查；
- 基于真实科研任务的前向测试案例。

提交修改时，请说明适用场景、改动原因和验证方法，避免加入仅对单个项目有效的临时规则。
