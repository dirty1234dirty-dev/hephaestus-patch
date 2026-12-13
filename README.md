<div align="center">
  <img src="assets/banner.jpg" alt="Hephaestus Patch — Mousai Atelier 08" width="100%">
</div>

<h1 align="center">Hephaestus Patch · Developer Collaboration</h1>

<p align="center"><b>Make a change easy to review, not just easy to write.</b></p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/hephaestus-patch"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-hephaestus--patch-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
  <img alt="Version" src="https://img.shields.io/badge/version-1.1.0-blue?style=flat-square">
</p>

<p align="center"><b>English</b> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center">Part of <b>Mousai Atelier</b> — ten standalone Agent Skills. Built by <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch">OLITHM</a>.</p>

---

## OlithmRouter · Unified LLM API Gateway

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — unified LLM API gateway: one key for GPT, Claude, and Gemini" width="100%">
    </picture>
  </a>
</div>

Every skill in this series is built and maintained by OLITHM, and agents need a dependable model endpoint to run on. [**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch) is our own **unified LLM API gateway**: **one API key, one Base URL**. A single domain speaks the **OpenAI, Anthropic, and Gemini** protocols natively and serves GPT, Claude, Gemini, Grok, DeepSeek, GLM, Kimi, and more. Codex, Claude Code, Gemini CLI, and OpenCode connect by changing one line of Base URL. Stable groups hold a 99%+ availability rate, failover happens only when an upstream really errors, models are never silently downgraded, and usage is metered and itemised.

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch"><img alt="Website" src="https://img.shields.io/badge/website-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch"><img alt="Model catalog" src="https://img.shields.io/badge/models-live%20pricing-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch"><img alt="API docs" src="https://img.shields.io/badge/API%20docs-quick%20start-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="One-click Windows client" src="https://img.shields.io/badge/Windows%20client-one--click%20setup-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## What it is

Hephaestus Patch is a standalone Agent Skill for developer collaboration. It produces reviewable change plans, resolves merge conflicts through a three-way comparison, draws technical diagrams, builds self-contained HTML prototypes, and writes PR summaries grounded in the net diff.

- Technical change plans: current state, options and trade-offs, impact, steps, risks, rollback, acceptance evidence, and explicit non-goals.
- Merge conflict analysis: base / ours / theirs comparison, conflict classification, preservation of both intents, and a post-merge test.
- Technical diagrams: architecture, flow, sequence, ER, and state diagrams in Mermaid, SVG, or draw.io, with render verification.
- Interactive prototypes: a single self-contained HTML file that opens offline and communicates flow and state with fake data.
- PR preparation: net-change summary, risks, test evidence, review replies, and a squash message.

## Who it is for

**Good fit:** Developers who need a plan reviewed by others, maintainers handling multi-person branches, and technical leads who need to explain a system clearly.

**Not a fit:** Product strategy, visual brand design, or deployment and permission changes that require human approval.

## What you get

- A plan that states what will not be done.
- A rollback and an acceptance check for every risky step.
- A conflict resolution that preserves both sides' intent and is tested after merge.
- A diagram that actually renders in the chosen format.
- A PR summary that matches the net diff, not the author's memory.

## Install in 30 seconds

Each project is one self-contained folder. Copy it into your agent's skills directory and keep the folder name as the skill name.

```bash
git clone https://github.com/dirty1234dirty-dev/hephaestus-patch.git

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/hephaestus-patch/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/hephaestus-patch?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/hephaestus-patch/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R hephaestus-patch ~/.claude/skills/hephaestus-patch

# Codex
mkdir -p ~/.codex/skills
cp -R hephaestus-patch ~/.codex/skills/hephaestus-patch

# OpenCode (project-local)
mkdir -p .opencode/skills
cp -R hephaestus-patch .opencode/skills/hephaestus-patch
```

For other clients that support Agent Skills, copy the same folder into that client's skills directory; use the client's official documentation for the exact path. Open a new session after installing.

## Quick start

Ask naturally. These prompts are intended to route here:

- Write a technical change plan for this request, including impact. Do not change code yet.
- Analyze this merge conflict and give me a base / ours / theirs comparison.
- Draw the system architecture in draw.io and Mermaid, and verify both open.

The plan comes before the patch. The conflict analysis preserves intent instead of choosing a side wholesale. The diagram task includes a mechanical render check, not just a description.

## Demo

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Hephaestus Patch · Developer Collaboration 15-second autoplay demo" width="100%"></a>
</p>

<sub>The 960×540, 20 fps WebP loops automatically. Click it to open the MP4 with audio (1280×720).</sub>

## How auto-trigger works

The agent reads only `name` and `description` from `SKILL.md` to decide whether to load this skill. The description packs four things into one line: the capability, English intent phrases, bilingual trigger words, and boundaries. That is why you can describe the task instead of calling a command.

The skill is selected when your request matches that intent. If it does not trigger, name it once explicitly, for example: “Use the Hephaestus Patch skill to ...”. Then confirm that the installed folder is named `hephaestus-patch`.

## Workflow

| Stage | Output | Done when |
|---|---|---|
| 1. Classify the request | Deliverable and acceptance method | One sentence says what will be delivered |
| 2. Read current state | Current-state notes | Git status, relevant files, and test commands |
| 3. Write the smallest plan | Plan document | Every step has a completion condition and a runnable rollback |
| 4. Produce artifacts | Plan / diagram / prototype / summary | Complete, openable, diffable, no placeholders |
| 5. Verify mechanically | Commands and results | Tests, render, parse, or browser open |
| 6. Hand off | Change list and risks | The next person does not need to ask what changed |

## Quality gates

- No steps are written without reading the current state.
- Rollback and acceptance always exist as a pair.
- A conflict is never resolved by selecting one side wholesale.
- Tests are never deleted to make a build green.
- An unrun test is never described as passing.

## Common failure modes

- A plan with no rollback and no evidence.
- A diagram that looks plausible but does not match the code.
- A conflict “resolved” by dropping one side's intent.
- A PR summary that hides risk or claims tests that never ran.

## Repository layout

```text
hephaestus-patch/
├── SKILL.md                        # Auto-trigger entry and workflow
├── README.md                     # This page (English)
├── README.zh-TW.md               # Traditional Chinese guide
├── README.zh-CN.md               # Simplified Chinese guide
├── LICENSE                         # AGPL-3.0
├── assets/
│   ├── banner.jpg                  # 1600×500 series banner
│   ├── demo.png                    # 1792×1024 key visual
│   ├── demo.mp4                    # 15-second, 720p demo (with audio)
│   └── demo.webp                    # 15-second autoplay WebP (20 fps)
├── references/
│   ├── change-plan.md              # Plan skeleton, impact map, prototype spec
│   ├── diagram-recipes.md          # Format choice, five diagram types, layout, verification
│   └── merge-and-pr.md             # Three-way comparison, conflict classes, PR and review
└── examples/
    ├── prompts.md                  # Six prompts that route here
    └── change-plan.example.md      # Complete fictional change plan
```

## Independence

This repository is one self-contained folder. It does not depend on another Mousai Atelier project or a paid service. It uses the tools already present in your project and degrades to plans and checklists when a renderer or browser is unavailable.

## Customization

You can change:

- Edit trigger words and English intent in `description`.
- Change plan fields, PR summary format, and commit conventions.
- Change default diagram formats and colors.
- Replace the prototype's state list and fake data.

Keep these invariants:

- Keep the rule that no current state means no steps.
- Keep rollback and acceptance paired.
- Keep the rules against wholesale conflict resolution and deleting tests.
- Keep the rule that unrun tests are not reported as passed.

## Mousai Atelier

Mousai Atelier is a set of ten independent, auto-triggering Agent Skills. Each folder installs and ships on its own; use only the ones you need.

| # | Skill | What it delivers |
|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | Shot tables, style locks, video prompts, edit QA |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 2D playable slice, sprites, level pacing, balance |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | Literature review, reading cards, drafts, review replies |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | Figure contracts, journal-style figures, editable PPTX |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | Topics, research, long-form drafts, de-AI editing |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | Posters, infographics, decks, logos, article layout |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | Character sheets, style distillation, batch QC |
| 08 | [**Hephaestus Patch** (this project)](https://github.com/dirty1234dirty-dev/hephaestus-patch) | Change plans, merge triage, diagrams, PR summaries |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush routes, checklists, handoff |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | SKILL.md, triggers, routing tests, evaluation, maintenance |

<!-- community:start -->
## Contributors and community

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/hephaestus-patch/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/hephaestus-patch&max=100&columns=14" alt="Hephaestus Patch contributors" />
  </a>
</p>

[Full contributor list](https://github.com/dirty1234dirty-dev/hephaestus-patch/graphs/contributors) · [Series contributors wall](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

This skill is polished by its community: trigger bug reports, extra examples, and documentation fixes all make it more reliable.

- [Contributing](CONTRIBUTING.md): bug reports, documentation fixes, examples, and pull requests
- [Code of Conduct](CODE_OF_CONDUCT.md): keep discussions professional and welcoming
- [Security policy](SECURITY.md): report vulnerabilities privately, never in a public issue
- [Support and sponsorship](SUPPORT.md): get help, discuss partnerships, sponsor the project
- [Discussions](https://github.com/dirty1234dirty-dev/hephaestus-patch/discussions): ask questions, share usage, vote on the roadmap

If this project saves you time, star it, share it with someone who needs it, or support maintenance through [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) or [olithm.com/me](https://www.olithm.com/me) (credit top-ups are usable through the OlithmRouter relay and count as sponsorship).
<!-- community:end -->

## License

AGPL-3.0. See [LICENSE](LICENSE). You may use, modify, and redistribute this skill under the GNU Affero General Public License v3.0; if you make a modified version available over a network, you must offer its corresponding source.

## Made by OLITHM

[OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch) builds agent skills, LLM tooling, and cross-platform software. Visit [olithm.com](https://olithm.com/) for products, services, and support.

If this skill saves you time, star the repository or share it with someone who needs it.

---

## Star history

<p align="center">
  <a href="https://star-history.com/#dirty1234dirty-dev/hephaestus-patch&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=dirty1234dirty-dev/hephaestus-patch&type=Date&theme=dark">
      <img src="https://api.star-history.com/svg?repos=dirty1234dirty-dev/hephaestus-patch&type=Date" alt="Star history of hephaestus-patch" width="600">
    </picture>
  </a>
</p>

<details>
<summary>🔎 關鍵詞 / Keywords：開發協作 Agent Skill · 變更計畫 · 合併衝突 · 架構圖（點開展開）</summary>

**繁中**：開發協作技能、變更計畫 Agent Skill、技術變更計畫、合併衝突、三方對比、架構圖、流程圖、時序圖、Mermaid、draw.io、HTML 原型、PR 摘要、代碼審查意見

**English**: developer workflow agent skill · technical change plan · merge conflict triage · three-way comparison · architecture diagrams · mermaid · drawio · interactive html prototype · pr summary

</details>
