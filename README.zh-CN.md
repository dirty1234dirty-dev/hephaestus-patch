<p align="center">
  <img src="assets/banner.jpg" alt="Hephaestus Patch — Mousai Atelier 08" width="100%">
</p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/hephaestus-patch"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-hephaestus--patch-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-FB923C?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <b>简体中文</b></p>

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/hephaestus-patch/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/hephaestus-patch?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/hephaestus-patch/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# Hephaestus Patch · 开发协作助手

> Mousai Atelier（缪思工坊）系列第 08 个项目 · 由 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch) 制作。


把需求、代码现况与 Git 状态，整理成可运行的变更计划、冲突解法、架构图、HTML 原型与 PR 摘要。Mousai Atelier（缪思工坊）系列项目之一，单独安装即可使用。

## OlithmRouter · 统一 LLM API 中转站

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — 统一 LLM API 中转站：一个 Key 接入 GPT、Claude、Gemini" width="100%">
    </picture>
  </a>
</div>

本系列技能由 OLITHM 制作与维护；Agent 要稳定跑起来，还需要一个可靠的模型入口。[**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch) 是 OLITHM 自营的 **统一 LLM API 中转站**：**一个 API Key、一个 Base URL**，同一个域名原生支持 **OpenAI、Anthropic、Gemini** 三种协议，接入 GPT、Claude、Gemini、Grok、DeepSeek、GLM、Kimi 等模型。Codex、Claude Code、Gemini CLI、OpenCode 只改一行 Base URL 即可使用；稳定分组可用率 99%+，上游真出错才自动切换，模型绝不降级，按量计费、逐条可查。

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch"><img alt="官网" src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch"><img alt="模型广场" src="https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B%E5%BB%A3%E5%A0%B4-%E5%8D%B3%E6%99%82%E5%83%B9%E6%A0%BC-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch"><img alt="API 文档" src="https://img.shields.io/badge/API%20%E6%96%87%E6%AA%94-%E5%BF%AB%E9%80%9F%E9%96%8B%E5%A7%8B-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="Windows 客户端" src="https://img.shields.io/badge/Windows%20%E5%AE%A2%E6%88%B6%E7%AB%AF-%E4%B8%80%E9%8D%B5%E9%85%8D%E7%BD%AE-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## 这是什么

工程协作最耗时的不是写程序，而是让别人相信你的改动是安全的：计划没有回滚、图对不上程序、冲突解掉一半、原型在别人电脑打不开、PR 摘要看不出风险。

Hephaestus Patch 处理五类交付：

- **技术变更计划**：现况、选项取舍、影响范围、步骤、风险、回滚、验收证据，并明确列出不做什么。
- **合并冲突分析**：以 base／ours／theirs 三方对比，分类冲突，保留双方意图，合并后实测。
- **技术图表**：架构、流程、时序、ER、状态图，输出 Mermaid、SVG 或 draw.io，并做渲染验证。
- **交互原型**：单档自包含 HTML，可脱机打开，用假数据沟通流程与状态。
- **PR 梳理**：净变更摘要、风险、测试证据、审查意见回复与 squash 消息。

适合：需要写方案给人审的开发者、要处理多人分支的维护者、要把系统讲清楚的技术负责人。

不适合：纯产品策略、视觉品牌设计、或需要代替人工核准的部署与权限变更。

## 安装

把本文件夹拷贝到 Agent 的 skills 目录，并改名为 `hephaestus-patch`：

```bash
# 取得项目
git clone https://github.com/dirty1234dirty-dev/hephaestus-patch.git

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R hephaestus-patch ~/.claude/skills/hephaestus-patch

# Codex
mkdir -p ~/.codex/skills
cp -R hephaestus-patch ~/.codex/skills/hephaestus-patch

# OpenCode（装在项目内）
mkdir -p .opencode/skills
cp -R hephaestus-patch .opencode/skills/hephaestus-patch
```

其他支持 Agent Skills 的客户端（Qoder、Cursor、Gemini CLI 等），放入其 skills 目录即可，路径以官方文档为准。安装后开新会话，直接描述任务。

## 快速开始

```text
帮我写这个需求的技术变更计划，列出影响范围，先不要改程序。
```

```text
分析这个合并冲突该怎么解，给我 base、ours、theirs 三方对比。
```

```text
把系统架构画成 draw.io 和 mermaid 图，并确认两份都能开。
```

## 演示

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Hephaestus Patch 15 秒自动播放演示" width="100%"></a>
</p>

960×540、20 fps 的 WebP 会自动循环播放；[点击打开有声 MP4](assets/demo.mp4)（1280×720，附原创环境音）。

画面为以生成式工具制作的原创示意，用来说明工作流与交付型态；视频由主视觉的慢速运镜、功能字幕与进度条构成，不是实际软件接口，也不含第三方商标图像或素材。

## 自动触发怎么运作

- description 同时包含能力、英文意图与触发词，例如「技术变更计划」「合并冲突」「架构图」「mermaid」「html原型」「审查意见」。
- 提到重构前方案、回滚、影响范围、三方对比时，会命中本技能。
- 只说「帮我设计一个页面」而没有交互原型或系统行为时，不应命中；那偏向视觉设计。
- 若你的团队把计划叫「RFC」或「技术提案」，把该词补进 description 即可，工作流不变。

## 工作流

| 阶段 | 产出 | 完成条件 |
|---|---|---|
| 分类需求 | 交付物与验收方式 | 一句话说清楚要交什么 |
| 读现况 | 现况笔记 | 有 Git 状态、相关文件与测试指令 |
| 写最小计划 | 计划文档 | 每步有完成条件，回滚可运行 |
| 产出成品 | 计划／图／原型／摘要 | 完整可开、可 diff、无占位字符串 |
| 机械验证 | 指令与结果 | 测试、渲染、解析或浏览器打开 |
| 交接 | 变更清单与风险 | 接手者不必再问改了什么 |

## 目录结构

```text
hephaestus-patch/
├── SKILL.md                        # 自动触发入口与工作流
├── README.md                     # 使用说明
├── LICENSE                         # AGPL-3.0
├── assets/
│   ├── banner.jpg              # 1600×500 系列 banner
│   ├── demo.png                    # 1792×1024 主视觉
│   ├── demo.mp4                    # 15 秒、720p 演示视频（有声）
│   └── demo.webp                    # 15 秒自动播放 WebP（20 fps）
├── references/
│   ├── change-plan.md              # 计划骨架、影响图、原型交付规格
│   ├── diagram-recipes.md          # 格式选择、五类图、版面与验证
│   └── merge-and-pr.md             # 三方对比、冲突分类、PR 与审查意见
└── examples/
    ├── prompts.md                  # 六条会路由到本技能的提示词
    └── change-plan.example.md      # 虚构项目的完整计划范例
```

## 独立性

本项目可单独安装、单独发布、单独版号，不依赖系列其他项目，也不引用项目外路径。没有 Git、绘图工具或浏览器时，仍可产出计划、冲突分析与图表原代码，并明确标示哪些验证尚未运行。所有范例数据皆为虚构。

## 客制化

可以改：

- description 的触发词与英文意图。
- 计划模板字段、PR 摘要格式、commit 规范。
- 图表缺省格式与配色。
- 原型的状态清单与假数据。

不要破坏：

- 没有现况就不写步骤。
- 回滚与验收必须成对存在。
- 冲突不得整批选一边，也不得删测试求绿灯。
- 未运行的测试不得写成通过。

## 系列导览

十个项目彼此独立；你现在看的是第 08 个。只安装这一个也能完整运作。

| # | 项目 | 一句话 |
|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | 把故事、口播、需求变成有镜头语言的动画与视频提示词 |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 从游戏企划到 2D 可玩原型，管手感、关卡与数值 |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | 学术检索、精读、写作、润色、审稿回复的完整流水线 |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | 论文配图从分析、定风格、出图到可编辑 PPT |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | 选题、调研、写稿、去 AI 味、一稿多平台 |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | 海报、信息图、演示文稿、Logo、公众号排版的视觉决策 |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | 角色设置、风格蒸馏、漫画分页与批量出图质检 |
| 08 | **Hephaestus Patch**（本项目） | 变更计划、合并冲突、架构图、HTML 原型与 PR 梳理 |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush 的制作路线、检查表与交接 |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | 打造、验证、评测、维护你自己的 Agent Skill |

## 由 OLITHM 制作

<p align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch"><img src="https://img.shields.io/badge/OLITHM-olithm.com-FB923C?style=for-the-badge&logo=googlechrome&logoColor=white" alt="OLITHM 官方网站"></a>
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories"><img src="https://img.shields.io/badge/GitHub-更多项目-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="更多项目"></a>
</p>

Mousai Atelier 是 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch) 的开源 Agent Skills 系列。若你需要 LLM API 中转、下载工具、自动化或客制技能，欢迎从官网开始。

<!-- community:start -->
## 贡献者与社群

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/hephaestus-patch/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/hephaestus-patch&max=100&columns=14" alt="Hephaestus Patch · 工程交付工坊 贡献者" />
  </a>
</p>

[完整贡献名单](https://github.com/dirty1234dirty-dev/hephaestus-patch/graphs/contributors) · [系列贡献墙](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

这个技能由社群一起打磨：回报触发错误、补充范例、修正文档，都会让它更可靠。

- [参与贡献](CONTRIBUTING.md)：问题回报、文档修正、范例补充、PR
- [行为准则](CODE_OF_CONDUCT.md)：让讨论保持专业与友善
- [安全性政策](SECURITY.md)：漏洞请私下回报，不要开公开 Issue
- [支持与赞助](SUPPORT.md)：取得协助、企业合作、赞助这个项目
- [Discussions](https://github.com/dirty1234dirty-dev/hephaestus-patch/discussions)：提问、分享用法、投票选下一批功能

如果这个项目帮你省下时间，欢迎按 Star、分享给需要的人，或通过 [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) 或 [olithm.com/me](https://www.olithm.com/me)（充值额度可同时用于 OlithmRouter 中转，也视为赞助） 支持后续维护。
<!-- community:end -->

## 授权

本项目以 GNU AGPL-3.0 授权发布。可商用、可修改、可再发布；所有文本、示例与程序均为原创，项目内不含其他项目的代码，也不标注来源。若将修改版作为网络服务提供，必须依 AGPL 提供对应源码。

## English summary

Hephaestus Patch is a standalone Agent Skill for developer collaboration. It produces reviewable change plans with impact maps, risks, rollback, and acceptance evidence; triages merge conflicts through a base/ours/theirs comparison; draws architecture, flow, sequence, ER, and state diagrams in Mermaid, SVG, or draw.io; builds self-contained interactive HTML prototypes; and writes PR summaries, review replies, and squash messages grounded in the net diff. It verifies artifacts mechanically and never claims unrun tests. It works without any other project in the series.

---

<details>
<summary>🔎 关键词 / Keywords：开发协作 Agent Skill · 变更计划 · 合并冲突 · 架构图（点开展开）</summary>

**繁中**：开发协作技能、变更计划 Agent Skill、技术变更计划、合并冲突、三方对比、架构图、流程图、时序图、Mermaid、draw.io、HTML 原型、PR 摘要、代码审查意见

**English**: developer workflow agent skill · technical change plan · merge conflict triage · three-way comparison · architecture diagrams · mermaid · drawio · interactive html prototype · pr summary

</details>
