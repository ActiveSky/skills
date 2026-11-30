---
name: ccfa
description: "CCF-A 论文评审与投稿技能包：聚合 CCFA-Skills 的 7 个核心子技能，覆盖选题价值判断、论文科学评审与版本对比、claim/数值/图表/引用完整性核验、模板/页数/匿名/补充材料投稿检查、rebuttal 与 response letter，并内置 100+ 会议的 venue guide（含 IJCAI/NeurIPS/ICML/ACL/AAAI/CVPR）。触发词：审稿、论文评审、模拟审稿、投稿前检查、录用准备度、审稿意见、回复审稿人、rebuttal、完整性核验、查引用、查数值、这个 idea 值不值得做、CCF-A、paper review、peer review、referee report、submission check、camera-ready check、response to reviewers。"
---

# ccfa：CCF-A 论文评审与投稿技能包

本 skill 聚合 [CCFA-Skills](https://github.com/mikubaka88/CCFA-Skills) 的 7 个核心子技能。**只加载当前任务需要的子技能，不要一次读完。**

## 硬性规则

1. 子技能优先于本路由；进入某个子技能后，按它的 `SKILL.md` 执行。
2. 每个 CCFA 任务先读 `ccf-humanization/SKILL.md`（表达基线），再读 `ccf-common/SKILL.md`（协调、证据、隐私与文件契约），然后进入专业子技能。两者不可跳过。
3. 证据边界：不编造引用、结果、缺失的相关工作、审稿共识、分数变化或录用概率。
4. 未授权不改稿：评审或审计请求不等于修改授权；修改前逐项确认。
5. 私有稿件与评审内容只在授权范围内使用；对外检索使用 public-safe 查询。
6. 输出语言跟随用户：中文任务用中文，英文任务用英文。

## 路由表

| 意图 | 读取 |
|---|---|
| 任何 CCFA 任务前的表达基线、去防御性写作 | `ccf-humanization/SKILL.md` |
| 家族协调、证据/隐私/文件契约、任务模式 | `ccf-common/SKILL.md` |
| 选题或想法值不值得做、创新与机制逻辑 | `ccf-idea-reviewer/SKILL.md` |
| 论文科学评审、版本对比、录用准备度、审稿报告 | `ccf-paper-reviewer/SKILL.md` |
| claim、数值、术语、图表、引用的一致性核验 | `ccf-integrity-auditor/SKILL.md` |
| 模板、页数、匿名、PDF、补充材料、投稿门控 | `ccf-submission-checker/SKILL.md` |
| rebuttal、response letter、修订记录 | `ccf-rebuttal-writer/SKILL.md` |
| 会议规则总览与导航 | `ccf-paper-writer/references/venue-guides/index.md` |
| 目标会议的具体指南（IJCAI/NeurIPS/ICML/ACL/AAAI/CVPR 等） | `ccf-paper-writer/references/venue-guides/<venue>.md` |

## 常用入口

- “审一下这篇稿子” / “模拟审稿” → humanization → common → `ccf-paper-reviewer`
- “投稿前检查能不能投” → humanization → common → `ccf-submission-checker`
- “这个 idea 值不值得做” → humanization → common → `ccf-idea-reviewer`
- “核对论文里的数字/引用/图表” → humanization → common → `ccf-integrity-auditor`
- “帮我回复审稿人” → humanization → common → `ccf-rebuttal-writer`
- “IJCAI 的页数和匿名要求是什么” → `ccf-paper-writer/references/venue-guides/ijcai.md`，再按需进入 `ccf-submission-checker`

## 共享引用（部分 vendoring）

`ccf-paper-writer/` 只保留被上述技能引用的共享文件：100+ 会议的 `ccf-paper-writer/references/venue-guides/`、`prose-quality-guardrails.md`、`materials-to-manuscript.md`、`writing-execution.md`、`section-modules.md`、`table-style-guide.md`、`ccf-paper-writer/scripts/check_prose_quality.py`，以及 exemplar 卡片与 README（不含 PDF）。

`ccf-pipeline-orchestrator/` 和 `ccf-skill-forger/` 只保留被 `ccf-common` 引用的少量文件。

## 不包含

- 完整论文写作流程（`ccf-paper-writer` 的其余部分）
- 科研绘图（`ccf-visual-composer`）
- LaTeX 模板库（`ccf-latex-templates`）
- 文献检索与监控、实验设计、科研工程、选题优化、项目脚手架、流程编排的完整技能
- 需要这些能力时，安装上游完整仓库：`npx skills add mikubaka88/CCFA-Skills`

## 上游与许可

- 上游：`mikubaka88/CCFA-Skills`，快照 commit 见 `UPSTREAM_VERSION`
- 许可：MIT，见 `UPSTREAM_LICENSE`
- 裁剪范围、署名与有意省略的文件：见 `THIRD_PARTY_NOTICES.md`
