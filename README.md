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

## 归档历史

- 2026-12-25：首份周报（EIM-1 智能体行为、奖励寻求实证、混元 Hy4.1 flash、HF 投毒事件、联邦智能上限提案）
- 2026-12-25：GitHub 有趣项目精选（freefall、sculta、mitnc、iDroid、Arke、phonebox、rust-anything、FreeHand）
- 2026-12-25：sculta 实测记录（notes/sculta/，法兰/螺栓建模，报错教学、断言回滚、语法坑位）