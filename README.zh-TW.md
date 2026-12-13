<p align="center">
  <img src="assets/banner.jpg" alt="Hephaestus Patch — Mousai Atelier 08" width="100%">
</p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/hephaestus-patch"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-hephaestus--patch-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-FB923C?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
</p>

<p align="center"><a href="README.md">English</a> · <b>繁體中文</b> · <a href="README.zh-CN.md">简体中文</a></p>

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/hephaestus-patch/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/hephaestus-patch?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/hephaestus-patch/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# Hephaestus Patch · 開發協作助手

> Mousai Atelier（繆思工坊）系列第 08 個專案 · 由 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch) 製作。


把需求、程式碼現況與 Git 狀態，整理成可執行的變更計畫、衝突解法、架構圖、HTML 原型與 PR 摘要。Mousai Atelier（繆思工坊）系列專案之一，單獨安裝即可使用。

## OlithmRouter · 統一 LLM API 中轉站

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — 統一 LLM API 中轉站：一個 Key 接入 GPT、Claude、Gemini" width="100%">
    </picture>
  </a>
</div>

本系列技能由 OLITHM 製作與維護；Agent 要穩定跑起來，還需要一個可靠的模型入口。[**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch) 是 OLITHM 自營的 **統一 LLM API 中轉站**：**一個 API Key、一個 Base URL**，同一個域名原生支援 **OpenAI、Anthropic、Gemini** 三種協議，接入 GPT、Claude、Gemini、Grok、DeepSeek、GLM、Kimi 等模型。Codex、Claude Code、Gemini CLI、OpenCode 只改一行 Base URL 即可使用；穩定分組可用率 99%+，上游真出錯才自動切換，模型絕不降級，按量計費、逐條可查。

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch"><img alt="官網" src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch"><img alt="模型廣場" src="https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B%E5%BB%A3%E5%A0%B4-%E5%8D%B3%E6%99%82%E5%83%B9%E6%A0%BC-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch"><img alt="API 文檔" src="https://img.shields.io/badge/API%20%E6%96%87%E6%AA%94-%E5%BF%AB%E9%80%9F%E9%96%8B%E5%A7%8B-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="Windows 客戶端" src="https://img.shields.io/badge/Windows%20%E5%AE%A2%E6%88%B6%E7%AB%AF-%E4%B8%80%E9%8D%B5%E9%85%8D%E7%BD%AE-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## 這是什麼

工程協作最耗時的不是寫程式，而是讓別人相信你的改動是安全的：計畫沒有回滾、圖對不上程式、衝突解掉一半、原型在別人電腦打不開、PR 摘要看不出風險。

Hephaestus Patch 處理五類交付：

- **技術變更計畫**：現況、選項取捨、影響範圍、步驟、風險、回滾、驗收證據，並明確列出不做什麼。
- **合併衝突分析**：以 base／ours／theirs 三方對比，分類衝突，保留雙方意圖，合併後實測。
- **技術圖表**：架構、流程、時序、ER、狀態圖，輸出 Mermaid、SVG 或 draw.io，並做渲染驗證。
- **互動原型**：單檔自包含 HTML，可離線開啟，用假資料溝通流程與狀態。
- **PR 梳理**：淨變更摘要、風險、測試證據、審查意見回覆與 squash 訊息。

適合：需要寫方案給人審的開發者、要處理多人分支的維護者、要把系統講清楚的技術負責人。

不適合：純產品策略、視覺品牌設計、或需要代替人工核准的部署與權限變更。

## 安裝

把本資料夾複製到 Agent 的 skills 目錄，並改名為 `hephaestus-patch`：

```bash
# 取得專案
git clone https://github.com/dirty1234dirty-dev/hephaestus-patch.git

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R hephaestus-patch ~/.claude/skills/hephaestus-patch

# Codex
mkdir -p ~/.codex/skills
cp -R hephaestus-patch ~/.codex/skills/hephaestus-patch

# OpenCode（裝在專案內）
mkdir -p .opencode/skills
cp -R hephaestus-patch .opencode/skills/hephaestus-patch
```

其他支援 Agent Skills 的客戶端（Qoder、Cursor、Gemini CLI 等），放入其 skills 目錄即可，路徑以官方文件為準。安裝後開新會話，直接描述任務。

## 快速開始

```text
幫我寫這個需求的技術變更計畫，列出影響範圍，先不要改程式。
```

```text
分析這個合併衝突該怎麼解，給我 base、ours、theirs 三方對比。
```

```text
把系統架構畫成 draw.io 和 mermaid 圖，並確認兩份都能開。
```

## 演示

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Hephaestus Patch 15 秒自動播放演示" width="100%"></a>
</p>

960×540、20 fps 的 WebP 會自動循環播放；[點擊開啟有聲 MP4](assets/demo.mp4)（1280×720，附原創環境音）。

畫面為以生成式工具製作的原創示意，用來說明工作流與交付型態；影片由主視覺的慢速運鏡、功能字幕與進度條構成，不是實際軟體介面，也不含第三方商標圖像或素材。

## 自動觸發怎麼運作

- description 同時包含能力、英文意圖與觸發詞，例如「技術變更計畫」「合併衝突」「架構圖」「mermaid」「html原型」「審查意見」。
- 提到重構前方案、回滾、影響範圍、三方對比時，會命中本技能。
- 只說「幫我設計一個頁面」而沒有互動原型或系統行為時，不應命中；那偏向視覺設計。
- 若你的團隊把計畫叫「RFC」或「技術提案」，把該詞補進 description 即可，工作流不變。

## 工作流

| 階段 | 產出 | 完成條件 |
|---|---|---|
| 分類需求 | 交付物與驗收方式 | 一句話說清楚要交什麼 |
| 讀現況 | 現況筆記 | 有 Git 狀態、相關檔案與測試指令 |
| 寫最小計畫 | 計畫文件 | 每步有完成條件，回滾可執行 |
| 產出成品 | 計畫／圖／原型／摘要 | 完整可開、可 diff、無佔位字串 |
| 機械驗證 | 指令與結果 | 測試、渲染、解析或瀏覽器開啟 |
| 交接 | 變更清單與風險 | 接手者不必再問改了什麼 |

## 目錄結構

```text
hephaestus-patch/
├── SKILL.md                        # 自動觸發入口與工作流
├── README.md                     # 使用說明
├── LICENSE                         # AGPL-3.0
├── assets/
│   ├── banner.jpg              # 1600×500 系列 banner
│   ├── demo.png                    # 1792×1024 主視覺
│   ├── demo.mp4                    # 15 秒、720p 演示影片（有聲）
│   └── demo.webp                    # 15 秒自動播放 WebP（20 fps）
├── references/
│   ├── change-plan.md              # 計畫骨架、影響圖、原型交付規格
│   ├── diagram-recipes.md          # 格式選擇、五類圖、版面與驗證
│   └── merge-and-pr.md             # 三方對比、衝突分類、PR 與審查意見
└── examples/
    ├── prompts.md                  # 六條會路由到本技能的提示詞
    └── change-plan.example.md      # 虛構專案的完整計畫範例
```

## 獨立性

本專案可單獨安裝、單獨發布、單獨版號，不依賴系列其他專案，也不引用專案外路徑。沒有 Git、繪圖工具或瀏覽器時，仍可產出計畫、衝突分析與圖表原始碼，並明確標示哪些驗證尚未執行。所有範例資料皆為虛構。

## 客製化

可以改：

- description 的觸發詞與英文意圖。
- 計畫模板欄位、PR 摘要格式、commit 規範。
- 圖表預設格式與配色。
- 原型的狀態清單與假資料。

不要破壞：

- 沒有現況就不寫步驟。
- 回滾與驗收必須成對存在。
- 衝突不得整批選一邊，也不得刪測試求綠燈。
- 未執行的測試不得寫成通過。

## 系列導覽

十個專案彼此獨立；你現在看的是第 08 個。只安裝這一個也能完整運作。

| # | 專案 | 一句話 |
|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | 把故事、口播、需求變成有鏡頭語言的動畫與影片提示詞 |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 從遊戲企劃到 2D 可玩原型，管手感、關卡與數值 |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | 學術檢索、精讀、寫作、潤色、審稿回覆的完整流水線 |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | 論文配圖從分析、定風格、出圖到可編輯 PPT |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | 選題、調研、寫稿、去 AI 味、一稿多平台 |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | 海報、信息圖、簡報、Logo、公眾號排版的視覺決策 |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | 角色設定、風格蒸餾、漫畫分頁與批量出圖質檢 |
| 08 | **Hephaestus Patch**（本專案） | 變更計畫、合併衝突、架構圖、HTML 原型與 PR 梳理 |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush 的製作路線、檢查表與交接 |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | 打造、驗證、評測、維護你自己的 Agent Skill |

## 由 OLITHM 製作

<p align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch"><img src="https://img.shields.io/badge/OLITHM-olithm.com-FB923C?style=for-the-badge&logo=googlechrome&logoColor=white" alt="OLITHM 官方網站"></a>
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories"><img src="https://img.shields.io/badge/GitHub-更多專案-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="更多專案"></a>
</p>

Mousai Atelier 是 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=hephaestus-patch) 的開源 Agent Skills 系列。若你需要 LLM API 中轉、下載工具、自動化或客製技能，歡迎從官網開始。

<!-- community:start -->
## 貢獻者與社群

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/hephaestus-patch/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/hephaestus-patch&max=100&columns=14" alt="Hephaestus Patch · 工程交付工坊 貢獻者" />
  </a>
</p>

[完整貢獻名單](https://github.com/dirty1234dirty-dev/hephaestus-patch/graphs/contributors) · [系列貢獻牆](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

這個技能由社群一起打磨：回報觸發錯誤、補充範例、修正文件，都會讓它更可靠。

- [參與貢獻](CONTRIBUTING.md)：問題回報、文件修正、範例補充、PR
- [行為準則](CODE_OF_CONDUCT.md)：讓討論保持專業與友善
- [安全性政策](SECURITY.md)：漏洞請私下回報，不要開公開 Issue
- [支援與贊助](SUPPORT.md)：取得協助、企業合作、贊助這個專案
- [Discussions](https://github.com/dirty1234dirty-dev/hephaestus-patch/discussions)：提問、分享用法、投票選下一批功能

如果這個專案幫你省下時間，歡迎按 Star、分享給需要的人，或透過 [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) 或 [olithm.com/me](https://www.olithm.com/me)（充值額度可同時用於 OlithmRouter 中轉，也視為贊助） 支持後續維護。
<!-- community:end -->

## 授權

本專案以 GNU AGPL-3.0 授權發布。可商用、可修改、可再發布；所有文字、示例與程式均為原創，專案內不含其他專案的程式碼，也不標註來源。若將修改版作為網路服務提供，必須依 AGPL 提供對應原始碼。

## English summary

Hephaestus Patch is a standalone Agent Skill for developer collaboration. It produces reviewable change plans with impact maps, risks, rollback, and acceptance evidence; triages merge conflicts through a base/ours/theirs comparison; draws architecture, flow, sequence, ER, and state diagrams in Mermaid, SVG, or draw.io; builds self-contained interactive HTML prototypes; and writes PR summaries, review replies, and squash messages grounded in the net diff. It verifies artifacts mechanically and never claims unrun tests. It works without any other project in the series.

---

<details>
<summary>🔎 關鍵詞 / Keywords：開發協作 Agent Skill · 變更計畫 · 合併衝突 · 架構圖（點開展開）</summary>

**繁中**：開發協作技能、變更計畫 Agent Skill、技術變更計畫、合併衝突、三方對比、架構圖、流程圖、時序圖、Mermaid、draw.io、HTML 原型、PR 摘要、代碼審查意見

**English**: developer workflow agent skill · technical change plan · merge conflict triage · three-way comparison · architecture diagrams · mermaid · drawio · interactive html prototype · pr summary

</details>
