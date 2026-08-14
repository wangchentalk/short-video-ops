# short-video-ops

> 短视频运营模块化方法论与交付模板。覆盖从账号定位到商业变现的完整运营闭环，按六大核心模块组织，可独立查阅，也可直接产出可填写的交付物。

![License](https://img.shields.io/badge/License-MIT-yellow.svg)
![Modules](https://img.shields.io/badge/Modules-6-blue.svg)
![Platforms](https://img.shields.io/badge/Platforms-抖音%20%7C%20快手%20%7C%20视频号%20%7C%20小红书-lightgrey.svg)

---

## 大纲

- [它解决什么问题](#它解决什么问题)
- [第 1 步：结构搭建（模块地图）](#第-1-步结构搭建模块地图)
- [第 2 步：快速开始](#第-2-步快速开始)
- [第 3 步：安装说明](#第-3-步安装说明)
- [核心模块 API（触发意图 → 文件）](#核心模块-api触发意图--文件)
- [底层思维模型](#底层思维模型)
- [目录结构](#目录结构)
- [设计取舍](#设计取舍)
- [贡献指南](#贡献指南)
- [许可](#许可)

---

## 它解决什么问题

短视频运营常被拆成零散技巧，缺少统一逻辑骨架。本仓库把运营还原为两件事：持续生产被目标用户需要的内容，并让分发系统识别并放大它。所有模块用同一组思维模型统领，避免经验碎片化。

适用人群：自媒体博主、运营、店主、新手小白，以及任何想把短视频做成可迭代闭环的人。

---

## 第 1 步：结构搭建（模块地图）

整套能力围绕六个核心模块展开，每个模块独立成文件，按需加载：

| 模块 | 关注点 | 文件 |
| --- | --- | --- |
| 账号定位 | 三维定位、受众画像、垂直度、账号基建 | `references/module-01-positioning.md` |
| 内容策划 | 选题双轨、爆款结构、三有原则、栏目化 | `references/module-02-content.md` |
| 拍摄剪辑 | 收音、完播导向剪辑、封面调色、BGM | `references/module-03-production.md` |
| 发布运营 | 算法指标、负反馈红线、发布时机、评论区 | `references/module-04-publishing.md` |
| 数据分析 | 漏斗分层、诊断组合、A/B 测试、工具栈 | `references/module-05-analytics.md` |
| 变现路径 | 五大模式、私域承接、调性匹配、合规边界 | `references/module-06-monetization.md` |

辅助文件：`references/glossary.md` 集中存放术语与平台算法参数（完播率均值、负反馈红线等）。这些数值会随平台策略变化，已标注为「可配置参数，需附更新日期」，请勿当作固定常量。

---

## 第 2 步：快速开始

把本仓库整体放入你的 skills 目录（目录名保持 `short-video-ops`），即可在对话中以相关意图触发。最小上手示例：

```
用户：帮我规划一个知识付费账号的定位
→ 路由到 references/module-01-positioning.md，输出三维定位法与检查清单

用户：给我一个短视频脚本模板
→ 复制 assets/template-script.template.md，替换 {{...}} 占位符后交付

用户：诊断这条视频的数据
→ 路由到 references/module-05-analytics.md，用漏斗分层定位问题环节
```

四位可直接产出的交付物：

- 账号定位表 → `assets/template-account-positioning.template.md`
- 短视频脚本 → `assets/template-script.template.md`
- 发布检查表 → `assets/checklist-publishing.template.md`
- 数据周报 → `assets/template-data-weekly.template.md`

---

## 第 3 步：安装说明

方式一：链接一键安装（推荐）
把下面这句话直接发给你的 Agent 软件即可，无需任何手动操作（点击代码块右上角的复制按钮可一键复制链接）：

```
安装这个Skill 技能 https://github.com/wangchentalk/short-video-ops
```

给到你的 Agent 软件（如 Workbuddy、豆包、TraeWork、千问办公等），直接等待 agent 软件自动安装即可。

方式二：通过 Git 克隆到本地 skills 目录

```bash
# 进入你的 skills 根目录后执行
git clone https://github.com/wangchentalk/short-video-ops.git short-video-ops
```

克隆完成后，目录结构应为 `skills/short-video-ops/`，其中包含 `SKILL.md` 与 `references/`、`assets/` 子目录。无需额外构建步骤，开箱即用。

如需更新到最新版本，在仓库目录内执行 `git pull` 即可。

---

## 核心模块 API（触发意图 → 文件）

当用户提出以下意图时，加载对应 reference 文件：

| 用户意图 | 加载文件 |
| --- | --- |
| 账号定位、人设、赛道选择 | `references/module-01-positioning.md` |
| 内容选题、脚本结构、爆款方法论 | `references/module-02-content.md` |
| 拍摄与剪辑的完播率优化 | `references/module-03-production.md` |
| 发布时机、标签、评论区、平台算法 | `references/module-04-publishing.md` |
| 数据指标诊断、漏斗分析、A/B 测试 | `references/module-05-analytics.md` |
| 变现模式选择、私域承接、合规边界 | `references/module-06-monetization.md` |
| 术语与平台参数查询 | `references/glossary.md` |

产出路由：用户需要文件时，从 `assets/` 复制对应模板，将 `{{...}}` 占位符替换为真实内容后交付。

---

## 底层思维模型

- **第一性原理**：剥离平台差异后，运营只剩「生产被需要的内容」与「让分发系统识别放大」两件事。
- **AARRR 海盗模型**：获取、激活、留存、变现、自传播，对应账号从冷启动到商业化的生命周期。
- **PDCA 运营环**：策划、制作、发布、复盘，构成可无限迭代的飞轮，数据分析是环上的校准器。

---

## 目录结构

```
short-video-ops/
├── SKILL.md
├── README.md
├── references/
│   ├── module-01-positioning.md
│   ├── module-02-content.md
│   ├── module-03-production.md
│   ├── module-04-publishing.md
│   ├── module-05-analytics.md
│   ├── module-06-monetization.md
│   └── glossary.md
└── assets/
    ├── template-account-positioning.template.md
    ├── template-script.template.md
    ├── checklist-publishing.template.md
    └── template-data-weekly.template.md
```

---

## 设计取舍

每个模块均给出辩证视角，而非单向建议：

- 垂直度提升算法识别效率，也会抬高流量天花板；过度垂直触顶，过度宽泛则标签模糊。
- 追热点换短期流量，可能稀释人设；纯垂直稳定，易错过平台红利。
- 画质存在「及格线」而非越高越好，达标后即应把资源投向内容本身。
- 过早变现损伤信任、缩短账号寿命；纯内容不变现则难以为继。可持续的临界点在于先交付价值，再自然转化。

---

## 贡献指南

欢迎通过以下方式完善本仓库：

1. Fork 后新建分支（`git checkout -b feature/your-module`）。
2. 修改或新增模块文档，保持 `references/` 下 kebab-case 命名与统一结构（目标 / 关键要点 / 常见坑位 / 检查清单 / 关联模板）。
3. 平台算法相关数值统一写入 `references/glossary.md`，并标注更新日期，不要写死在模块文档中。
4. 提交信息清晰说明改动目的，向 `main` 分支发起 Pull Request。

提交前请确认 `SKILL.md` 内的路由表与新增文件一致，避免链接失效。

---

## 许可

MIT License。作者：AI·王陈说。
