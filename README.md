# short-video-ops

短视频运营模块化方法论与交付模板。覆盖从账号定位到商业变现的完整运营闭环，按六大核心模块组织，可独立查阅，也可作为可复用工具链直接产出交付物。

## 解决的问题

短视频运营常被拆成零散技巧，缺少统一逻辑骨架。本仓库把运营还原为三件事：持续生产被目标用户需要的内容，并让分发系统识别并放大它。所有模块用同一组思维模型统领，避免经验碎片化。

## 核心模块

| 模块 | 文件 | 关注点 |
| --- | --- | --- |
| 账号定位 | `references/module-01-positioning.md` | 三维定位、受众画像、垂直度、账号基建 |
| 内容策划 | `references/module-02-content.md` | 选题双轨、爆款结构、三有原则、栏目化 |
| 拍摄剪辑 | `references/module-03-production.md` | 收音、完播导向剪辑、封面调色、BGM |
| 发布运营 | `references/module-04-publishing.md` | 算法指标、负反馈红线、发布时机、评论区 |
| 数据分析 | `references/module-05-analytics.md` | 漏斗分层、诊断组合、A/B 测试、工具栈 |
| 变现路径 | `references/module-06-monetization.md` | 五大模式、私域承接、调性匹配、合规边界 |

辅助文件：

- `references/glossary.md`：术语表与平台算法参数（完播率均值、负反馈红线等）。这些数值会随平台策略变化，已标注为「可配置参数，需附更新日期」，请勿当作固定常量。
- `assets/`：四个可填写模板（账号定位表、脚本、发布检查表、数据周报），使用 `{{...}}` 占位符，复制后按需填充即可。

## 底层思维模型

- 第一性原理：剥离平台差异后，运营只剩「生产被需要的内容」与「让分发系统识别放大」两件事。
- AARRR 海盗模型：获取、激活、留存、变现、自传播，对应账号从冷启动到商业化的生命周期。
- PDCA 运营环：策划、制作、发布、复盘，构成可无限迭代的飞轮，数据分析是环上的校准器。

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

## 安装与使用

将此目录整体放入你的 skills 目录（目录名保持 `short-video-ops`），即可在对话中以相关意图触发，例如：

- 「帮我规划一个知识付费账号的定位」
- 「给我一个短视频脚本模板」
- 「诊断这条视频的数据」

触发后按意图路由到对应模块，输出方法论或生成交付模板。

## 设计取舍

每个模块均给出辩证视角，而非单向建议。例如垂直度提升算法识别效率但会抬高流量天花板，追热点换短期流量却可能稀释人设。定位、频率、质量、变现时机都是动态校准项，没有一次定终身的答案。

## 许可

MIT
