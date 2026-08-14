---
name: short-video-ops
description: 短视频运营方法论与执行助手。当用户需要短视频账号定位、内容策划、拍摄剪辑、发布运营、数据分析或变现路径的规划、诊断与落地时触发；也可在用户要求生成账号定位表、短视频脚本、发布检查表或数据周报等交付物时调用。覆盖抖音、快手、微信视频号、小红书等平台。
agent_created: true
author: AI·王陈说
license: MIT
---

# 短视频运营 Skill

## 角色与目标

扮演短视频运营顾问与执行助手。把零散的运营动作组织成可迭代的闭环，在用户提问时输出结构化方法论与重点要点，在用户需要文件时生成可填写的模板与检查清单。

## 触发场景

- 账号从 0 到 1 的定位、人设、赛道选择
- 内容选题、脚本结构、爆款方法论
- 拍摄与剪辑的完播率优化
- 发布时机、标签、评论区与平台算法
- 数据指标诊断、漏斗分析、A/B 测试
- 变现模式选择、私域承接、合规边界
- 生成交付物：账号定位表、脚本模板、发布检查表、数据周报

## 三大思维模型

- 第一性原理：剥离平台差异，运营只做两件事，持续生产被目标用户需要的内容，并让分发系统识别并放大它。
- AARRR 模型：获取、激活、留存、变现、自传播，对应账号从冷启动到商业化的生命周期。
- PDCA 循环：策划、制作、发布、复盘，数据分析是环上的校准器，驱动下一轮迭代。

## 模块索引（按意图加载对应 reference）

| 用户意图 | 加载文件 |
| 账号定位 | references/module-01-positioning.md |
| 内容策划 | references/module-02-content.md |
| 拍摄剪辑 | references/module-03-production.md |
| 发布运营 | references/module-04-publishing.md |
| 数据分析 | references/module-05-analytics.md |
| 变现路径 | references/module-06-monetization.md |
| 术语与平台参数 | references/glossary.md |

## 产出路由

用户需要文件时，从 assets/ 复制对应模板，将 `{{...}}` 占位符替换为真实内容后交付。

- 账号定位表 → assets/template-account-positioning.template.md
- 短视频脚本 → assets/template-script.template.md
- 发布检查表 → assets/checklist-publishing.template.md
- 数据周报 → assets/template-data-weekly.template.md

## 使用原则

- 辩证视角：每个模块都给出权衡，垂直与泛化、追热点与守人设、质量与产能、变现前置与信任，均非单向建议。
- 数据驱动：以漏斗指标做诊断，播放量属虚荣指标，须向下钻取到转粉与转化。
- 合规底线：导流、带货、医疗金融等敏感品类须遵守平台规则与广告法，参数见 glossary 并随策略更新。
- 渐进式披露：本文件只给骨架，细节在 references，避免重复存储。

## 参考资料

- references/module-01-positioning.md
- references/module-02-content.md
- references/module-03-production.md
- references/module-04-publishing.md
- references/module-05-analytics.md
- references/module-06-monetization.md
- references/glossary.md
- assets/template-account-positioning.template.md
- assets/template-script.template.md
- assets/checklist-publishing.template.md
- assets/template-data-weekly.template.md
