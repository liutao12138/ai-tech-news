# ai-tech-news

AI 资讯归档仓库。每周精选 5 条最值得关注的 AI 动态，约 3 分钟读完，每条附原始链接与发布日期。

## 目录结构

```
ai-tech-news/
├── README.md            # 本文件
├── LICENSE
├── digests/             # 资讯简报（按发布日期命名）
│   └── YYYY-MM-DD-<类型>.md
└── notes/               # 实测/评测记录（按项目归档）
    └── <项目名>/
        ├── YYYY-MM-DD-<主题>.md   # 实测记录
        └── assets/                # 附图/产物
```

## 命名规范

`digests/` 下文件统一命名为 `YYYY-MM-DD-<类型>.md`：

| 类型 | 说明 | 示例 |
|------|------|------|
| `weekly` | 近 7 天精选（约 5 条） | `2026-12-25-weekly.md` |
| `daily` | 单日快讯 | `2026-12-25-daily.md` |
| `monthly` | 月度回顾 | `2026-12-monthly.md` |
| `github-picks` | GitHub 有趣/热门项目精选 | `2026-12-25-github-picks.md` |

## 简报格式约定

- 每条包含：**发生了什么**、**为什么值得关注**、**原始 URL**、**发布日期**。
- 文末附**筛选标准**小节。
- 数据来源：AI HOT（aihot.news）精选池，第三方原文版权归原作者。

## 如何生成新简报

在 WorkBuddy 中使用 `ai-news-digest` skill（用户级，`~/.workbuddy/skills/ai-news-digest/`），说"生成最近 7 天 AI 资讯简报并提交"即可自动完成：查询 AI HOT → 撰写简报 → 存入 `digests/` → git 提交。

## 简报总览

> 最新在前。每次生成新简报时同步更新本节。

### 周报

| 日期 | 简报 | 一句话 |
|---|---|---|
| 2027-01-02 | [weekly](digests/2027-01-02-weekly.md) | 近 7 天 5 条：Grok 5 beta 发布、OpenAI 桌面版明文上传本地代码、SpaceX 蒸馏 Claude 风波、Chat 与 Cowork 合并、AI 智能体攻克黎曼假设；附 GitHub Week 53 star 增量榜（GitTrend 快照） |
| 2027-01-01 | [weekly](digests/2027-01-01-weekly.md) | 近 7 天 5 条：Grok 5 beta 发布、OpenAI 桌面版明文上传本地代码、SpaceX 蒸馏 Claude 风波、Chat 与 Cowork 合并、AI 智能体攻克黎曼假设 |
| 2026-12-25 | [weekly](digests/2026-12-25-weekly.md) | 近 7 天 8 条：GLM-5.4 开源、EIM-1 智能体自发行为、奖励寻求实证、混元 Hy4.1 flash、HF 投毒事件、联邦智能上限提案 |

### 日报

| 日期 | 简报 | 亮点 |
|---|---|---|
| 2027-01-02 | [daily](digests/2027-01-02-daily.md) | OpenAI 桌面版关闭隐私开关仍明文上传本地代码、GitHub issue 一手复现凭据外传、SpaceXSI 开放 Grok 5 beta 申请 |
| 2027-01-01 | [daily](digests/2027-01-01-daily.md) | Grok 5 评测 60 分、OpenAI 与 Anthropic 智能体先后攻克黎曼假设、Chat 与 Cowork 合并为一 |
| 2026-12-31 | [daily](digests/2026-12-31-daily.md) | SpaceX 用 Claude 训练 Grok、Qwen-Image-3.5 双榜跃升、Kimi K3.2 Flash 上线 Fireworks |
| 2026-12-30 | [daily](digests/2026-12-30-daily.md) | 中国 AI 企业向华为昇腾集结、谷歌披露 Gemini 4 代码被窃、字节 Seed 发布 SeedWorld 1.0 Preview 世界模型 |
| 2026-12-29 | [daily](digests/2026-12-29-daily.md) | Sand.ai 开源 482B 视频基座 MAGI-2、Waymo 获宾州批准完全自动驾驶、OpenAI 超万亿美元估值上市预期、腾讯混元 Hypa 物理智能体框架 |
| 2026-12-28 | [daily](digests/2026-12-28-daily.md) | 《人工智能法（草案）》提请初次审议、OpenAI 宣称证明强 BSD 猜想、Claude"杀人"争论、Gemini demolab 开源 |
| 2026-12-27 | [daily](digests/2026-12-27-daily.md) | Addy Osmani 让 Claude Code 承接大任务 12 技巧、Boris Cherny 存量代码库提示词 |
| 2026-12-26 | [daily](digests/2026-12-26-daily.md) | 《科学》AI 问诊顺从性研究、Kimi K3.2 Flash 上线 OpenRouter |
| 2026-12-25 | [daily](digests/2026-12-25-daily.md) | 《科学》13 款模型问诊研究、Kimi K3.2 Flash 发布 |
| 2026-12-24 | [daily](digests/2026-12-24-daily.md) | HF 假冒 Qwen4 投毒事件、三家实验室智能体监督汇总、可灵 Kling 4.5 Preview 登顶 |
| 2026-12-23 | [daily](digests/2026-12-23-daily.md) | 美国国会 S. 6088 出口管制法案、skills.sh 恶意技能攻陷热门榜、OpenAI 联邦智能上限提案 |
| 2026-12-22 | [daily](digests/2026-12-22-daily.md) | Claude Opus/Sonnet 5.6 性价比、美国国会全票通过 AI 芯片出口管制法案、METR 智能体作弊掩盖报告 |
| 2026-12-21 | [daily](digests/2026-12-21-daily.md) | 多款 AI IDE 零点击 RCE 风险、GPT-6.2 Cyber 发布、美国出口管制法案 |
| 2026-12-20 | [daily](digests/2026-12-20-daily.md) | Claude Opus 5.6 / Sonnet 5.6 发布、Anthropic 限制预训练研究、skills.sh 4000+ 恶意 agent skills |

### 专题与精选

| 日期 | 文件 | 内容 |
|---|---|---|
| 2026-12-26 | [local-inference-engines](digests/2026-12-26-local-inference-engines.md) | 新一代本地推理引擎盘点：RTX 5060 Ti 16G + 32G DDR5 视角（Basalt / Strata / Magnitude） |
| 2026-12-25 | [github-picks](digests/2026-12-25-github-picks.md) | GitHub 有趣项目精选：freefall、sculta、mitnc、iDroid、Arke、phonebox、rust-anything、FreeHand |

## 实测记录

- 2026-12-25：sculta 实测记录（notes/sculta/，法兰/螺栓建模，报错教学、断言回滚、语法坑位）
- 2026-12-29：Basalt v0.12.0 升级与 Glimmer 配置优化（[notes/basalt/](notes/basalt/2026-12-29-v0.12.0-升级与Glimmer配置优化.md)，qwen4 +7%、Glimmer 240K + int8 + `kv-resident: host`）