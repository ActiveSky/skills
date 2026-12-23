# Skills

[English](README.md) · 简体中文

个人维护的 [Agent Skills](https://agentskills.io/) 集合，适用于 Claude Code、Codex、Gemini CLI 等支持开放 skill 格式的智能体。每个 skill 是 [`skills/`](skills/) 下的一个独立目录，入口文件为 `SKILL.md`。

## 安装

安装单个 skill：

```shell
npx skills add ActiveSky/skills --skill yuque-cli --global
```

安装本仓库全部 skill：

```shell
npx skills add ActiveSky/skills --global
```

安装到所有受支持的智能体（而不只是当前检测到的那个）：

```shell
npx skills add ActiveSky/skills --skill yuque-cli --global --agent '*'
```

skill 只在 `~/.agents/skills/` 存一份，再链接到各智能体的 skill 目录（Windows 上使用目录联接），改动源文件会立即对所有智能体生效。只有确实需要独立副本时才加 `--copy`。

## 可用 skill

| Skill | 说明 | 前置依赖 |
| --- | --- | --- |
| [`yuque-cli`](skills/yuque-cli/SKILL.md) | 通过内置的 `yuque-cli` 3.5.0 读写语雀知识库与文档。采用 cookie 认证，无需付费的语雀 API Token。 | `uv` + `skills/yuque-cli/bootstrap.ps1` |
| [`lark-plus`](skills/lark-plus/SKILL.md) | 飞书官方 28 个 skill 的统一入口（文档、云空间、多维表格、表格、消息、日历、邮件、任务、会议、知识库、OKR、审批等）。依赖官方 `lark-cli`；内置快照由 `larksuite/cli` release 自动同步。 | `lark-cli` |
| [`zotero-plus`](skills/zotero-plus/SKILL.md) | Zotero 论文库统一入口：把 arXiv 论文翻译成中文 PDF、解析预印本最终发表的会议/期刊并标注 CCF/CORE 等级、统一附件命名与标题。内置快照由 `ActiveSky/zotero-plus` 自动同步。 | `zotero-cli`（Zotero 运行中且开启本地 API） |
| [`mineru-document-extractor`](skills/mineru-document-extractor/SKILL.md) | 用 `mineru-open-api` 把 PDF、扫描件、图片、Word/PowerPoint/Excel 和网页转成 Markdown/HTML/LaTeX/DOCX。`flash-extract` 免 Token（10 MB / 20 页内），`extract` 需要 Token（支持 VLM 版面分析、多格式与批量）。内置快照由 `opendatalab/mineru-ecosystem` 手工同步。 | `mineru-open-api`；`extract`/`crawl` 另需 `MINERU_TOKEN` |
| [`ccfa`](skills/ccfa/SKILL.md) | CCF-A 论文评审与投稿技能包：聚合 CCFA-Skills 的 7 个核心子技能（选题判断、科学评审、完整性核验、投稿检查、rebuttal、humanization、common），内置 100+ 会议 venue guide（含 IJCAI/NeurIPS/ICML/ACL/AAAI）。内置快照来自 `mikubaka88/CCFA-Skills`。 | 部分脚本需要 Python 3.10+ / `uv` |
| [`tcapi`](skills/tencentcloud-api-skill/SKILL.md) | 腾讯云官方 API 助手：通过 `tccli` 查询、创建和管理 200+ 腾讯云产品资源。官方 `tencent-adm/tencentcloud-api-skill` ClawHub 包原样内置。 | 已配置凭证的 `tccli`，或执行 `tccli auth login` |

## 内置 CLI（vendored）

`yuque-cli` skill 把 PyPI 包 [`yuque-cli` 3.5.0](https://pypi.org/project/yuque-cli/) 的源码放在 [`skills/yuque-cli/vendor/`](skills/yuque-cli/vendor/)。上游包的元数据没有声明作者或许可证；来源、署名和本地修改见 [`THIRD_PARTY_NOTICES.md`](skills/yuque-cli/THIRD_PARTY_NOTICES.md)。

安装 skill 后，先初始化 Python 环境：

```powershell
cd ~/.agents/skills/yuque-cli
./bootstrap.ps1
./scripts/yuque.ps1 auth status
```

本地优化：

- `--parent ""` 把文档放到目录树顶层；`--parent <uuid>` 放到指定目录下。
- 大正文更新使用 `content_modified=true`，并对 Lake 文档或超过 30k 字符的正文改走 Lake HTML/ASL，修复“只更新标题、正文不变”的静默失败。
- Playwright 改为懒加载；只有 `auth login` 需要它。
- 补充 `yuque --json doc get ...`（全局选项放在子命令前）的用法。

## 内置飞书 skills

`lark-plus` 把官方 [`larksuite/cli`](https://github.com/larksuite/cli) 的 skills 内置在 `skills/lark-plus/lark-*/` 下。快照由 [`.github/workflows/sync-lark-plus.yml`](.github/workflows/sync-lark-plus.yml) 从上游最新 release 自动同步；同步的 tag 和 commit 记录在 `skills/lark-plus/UPSTREAM_VERSION`。上游使用 MIT 许可证，见 [`skills/lark-plus/UPSTREAM_LICENSE`](skills/lark-plus/UPSTREAM_LICENSE)。

本地同步与校验：

```powershell
./skills/lark-plus/scripts/sync-lark-skills.ps1 -Tag v1.0.98
./skills/lark-plus/scripts/validate-lark-plus.ps1
```

## 内置 zotero-plus skill

`zotero-plus` 在独立仓库 [`ActiveSky/zotero-plus`](https://github.com/ActiveSky/zotero-plus) 中开发，这里以内置快照的形式放在 `skills/zotero-plus/`。同步由 [`.github/workflows/sync-zotero-plus.yml`](.github/workflows/sync-zotero-plus.yml) 每周（及手动触发时）跟随上游 `main` 分支执行，同步的 commit 记录在 `skills/zotero-plus/UPSTREAM_VERSION`。上游使用 AGPL-3.0 许可证，见 [`skills/zotero-plus/LICENSE`](skills/zotero-plus/LICENSE)。

本地同步与校验：

```powershell
./scripts/sync-zotero-plus.ps1
./scripts/validate-zotero-plus.ps1
```

## 内置 CCFA skills

`ccfa` 从 [`mikubaka88/CCFA-Skills`](https://github.com/mikubaka88/CCFA-Skills) 聚合 7 个评审与投稿子技能，放在 `skills/ccfa/ccf-*/`。快照 commit 记录在 [`skills/ccfa/UPSTREAM_VERSION`](skills/ccfa/UPSTREAM_VERSION)。上游为 MIT 许可，见 [`skills/ccfa/UPSTREAM_LICENSE`](skills/ccfa/UPSTREAM_LICENSE)。

`ccf-paper-writer`、`ccf-pipeline-orchestrator`、`ccf-skill-forger` 只保留被这 7 个子技能引用的共享文件；exemplar PDF 和 LaTeX 模板库未打包。完整裁剪范围与署名见 [`skills/ccfa/THIRD_PARTY_NOTICES.md`](skills/ccfa/THIRD_PARTY_NOTICES.md)。

只安装这个聚合包：

```shell
npx skills add ActiveSky/skills --skill ccfa --global
```

## 内置腾讯云 API skill

`tcapi` 是 `tencent-adm` 在 ClawHub 发布的腾讯云官方 API 助手。官方包已原样内置在
[`skills/tencentcloud-api-skill/`](skills/tencentcloud-api-skill/)，来源、版本、指纹和
MIT-0 许可证记录见
[`THIRD_PARTY_NOTICES.md`](skills/tencentcloud-api-skill/THIRD_PARTY_NOTICES.md)。

只安装这个 skill：

```shell
npx skills add ActiveSky/skills --skill tcapi --global
```

## 仓库结构

```text
.
├── README.md
├── README.zh-CN.md
├── LICENSE
├── .github/
│   └── workflows/
│       ├── sync-lark-plus.yml
│       ├── sync-zotero-plus.yml
│       ├── validate-lark-plus.yml
│       └── validate-zotero-plus.yml
├── scripts/
│   ├── sync-zotero-plus.ps1
│   └── validate-zotero-plus.ps1
└── skills/
    ├── yuque-cli/
    │   ├── SKILL.md
    │   ├── bootstrap.ps1 / bootstrap.sh
    │   ├── requirements.txt
    │   ├── THIRD_PARTY_NOTICES.md
    │   ├── scripts/
    │   │   ├── yuque.py
    │   │   ├── yuque.ps1
    │   │   └── yuque.sh
    │   └── vendor/
    │       └── yuque_cli/  (vendored 3.5.0, 13 files)
    ├── lark-plus/
    │   ├── SKILL.md
    │   ├── UPSTREAM_VERSION
    │   ├── UPSTREAM_LICENSE
    │   ├── lark-*/  (28 vendored official skills)
    │   └── scripts/
    │       ├── sync-lark-skills.ps1
    │       └── validate-lark-plus.ps1
    ├── zotero-plus/
    │   ├── SKILL.md
    │   ├── UPSTREAM_VERSION
    │   ├── LICENSE
    │   ├── README.md / README.zh-CN.md
    │   ├── data/     (ccf.json, rankings.json)
    │   ├── scripts/  (translate, venue, workflow, naming, outline)
    │   └── state/
    ├── tencentcloud-api-skill/
    │   ├── SKILL.md
    │   ├── UPSTREAM_VERSION
    │   ├── UPSTREAM_LICENSE
    │   ├── THIRD_PARTY_NOTICES.md
    │   ├── skill-card.md
    │   ├── _meta.json
    │   ├── .clawhub/
    │   └── references/
    ├── mineru-document-extractor/
    │   ├── SKILL.md
    │   ├── CONTRIBUTING.md
    │   └── UPSTREAM_VERSION
    └── ccfa/
        ├── SKILL.md
        ├── UPSTREAM_VERSION
        ├── UPSTREAM_LICENSE
        ├── THIRD_PARTY_NOTICES.md
        ├── ccf-*/    (7 个 vendored 子技能)
        ├── ccf-paper-writer/  (仅共享引用)
        └── tools/
```

## 新增 skill

1. 创建 `skills/<skill-name>/SKILL.md`，YAML frontmatter 至少包含 `name` 和 `description`。description 决定触发时机，要写清“做什么”和“什么时候用”。
2. 保持 `SKILL.md` 聚焦。大段参考资料放 `references/`，可复用的确定性脚本放 `scripts/`。
3. 提交并推送后重新安装：`npx skills add ActiveSky/skills --global --agent '*'`。

## 许可证

本仓库自己的代码与文档使用 [MIT](LICENSE)。vendored 的 `yuque-cli` 源码单独署名于 [`skills/yuque-cli/THIRD_PARTY_NOTICES.md`](skills/yuque-cli/THIRD_PARTY_NOTICES.md)；上游包未声明许可证。内置的飞书 skills 来自 [`larksuite/cli`](https://github.com/larksuite/cli)，按 MIT 许可证使用，见 [`skills/lark-plus/UPSTREAM_LICENSE`](skills/lark-plus/UPSTREAM_LICENSE)。内置的 `zotero-plus` 快照来自 [`ActiveSky/zotero-plus`](https://github.com/ActiveSky/zotero-plus)，按 AGPL-3.0 许可证使用，见 [`skills/zotero-plus/LICENSE`](skills/zotero-plus/LICENSE)。内置的 `ccfa` 快照来自 [`mikubaka88/CCFA-Skills`](https://github.com/mikubaka88/CCFA-Skills)，按 MIT 许可证使用，见 [`skills/ccfa/UPSTREAM_LICENSE`](skills/ccfa/UPSTREAM_LICENSE)。内置的 `tencentcloud-api-skill` 包来自 [`tencent-adm/tencentcloud-api-skill`](https://clawhub.ai/tencent-adm/skills/tencentcloud-api-skill)，按 MIT-0 许可证使用，见 [`skills/tencentcloud-api-skill/UPSTREAM_LICENSE`](skills/tencentcloud-api-skill/UPSTREAM_LICENSE)。
