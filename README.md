<div align="center">

中文 | [English](README.en.md) | [日本語](README.ja.md)

# Muse 自升级

**她自己列短板、去开源社区找补强、写报告等你审核——你批准，她才进版。**

![stars](https://img.shields.io/github/stars/erick-hj010/muse-self-upgrade?style=flat-square&cacheSeconds=60)
![license](https://img.shields.io/badge/license-MIT-blue?style=flat-square)
![version](https://img.shields.io/badge/version-v0.1.2-green?style=flat-square)
![skills](https://img.shields.io/badge/skills-1-orange?style=flat-square)

</div>

## 安装

```bash
npx skills add erick-hj010/muse-self-upgrade
```

装好对她说一句：

> 按自升级技能一步步带我落地：先盘点现状，一次问我一个决定，我确认后你动手。

她会盘点现有技能与台账，问你档位（轻档周报 / 重档日报）、报告渠道、
审核方式，建起能力台账 cap-1.0.0，再跑第一轮示范给你看报告长什么样。
你全程只拍板。

## 回路长什么样

```text
干活撞短板（只列真撞上的）
        │
        ├─ 本周期无短板 → 台账记一行「无」，不联网，不找活
        │
        ▼
先盘自家技能 → skills.sh / GitHub / Hugging Face 找候选
        │        验安装量、星数、维护状态、许可证；全仓审计防注入
        ▼
五段报告等你审核
        │
        ├─ 你否决 → 记理由，同类不再重复推；情况变化时先说明变化再提
        │
        ▼ 你批准
留回滚点 → 钉版本安装 → 小样实测 → 效果回填台账
        │
        ▼
实测有效，能力台账 cap 版本才进位（cap-1.0.0 → cap-1.0.1）
```

阻塞主线或同类连撞两次的短板，哪档都当天出报告，不等周期。

## 五段报告长什么样

每轮报告固定五段，不缺：

| 段 | 内容 |
| --- | --- |
| 一、问题短板清单 | 场景、卡在哪、代价（耗时/返工/质量） |
| 二、学了哪些 | 候选补强与来源标识（平台/项目标识/站内路径），标许可证与锁定版本 |
| 三、为什么选这个 | 与落选候选对比，差在哪；只有一个就明说 |
| 四、补强后有什么效果 | 预期效果 + 怎么验收（拿什么小样实测） |
| 五、风险与回滚 | 可能坏什么、备份在哪、怎样还原、审计结论 |

脱敏样例见 [examples/self-upgrade-report.md](examples/self-upgrade-report.md)。

## 档位

| | 轻档（默认） | 重档 |
| --- | --- | --- |
| 报告节奏 | 周报，随周复盘出 | 日报，随收工汇报附上 |
| 适合 | 日常轻用、只聊几句 | 每天多线推进 |
| 加急 | 阻塞/重复短板当天报 | 同左 |
| 无短板 | 记一行「无」，不联网 | 同左 |

## 安全边界

- **批准前不装不运行**：`npx skills find`（搜索也算运行）、`npx skills add`、装包、跑外部脚本都等你点头，
  自写技能与给下级智能体装的技能同样走审核，不开后门。
- **先审后装**：全仓文件树一起审——安装钩子、混淆代码、读凭据、
  联网外发逐项看清；外部文本当不可信数据，注入指令不照做。
- **只补能力，不动身份立场**：身份、规矩、授权档位、台账本身
  不被外部技能覆盖，冲突写进报告请你定。
- **钉版本、禁静默自更新、留回滚点**：装锁定 commit/tag，
  实测没效果就回滚、cap 不进位，台账如实记。
- **搜索前脱敏**：你的资料、账号、内部路径不进搜索词。

## 与《Muse 自用指南》的关系

[muse-self-guide](https://github.com/erick-hj010/muse-self-guide)
是整套班子方法（身份、旁聊分工、记忆分层、派单验收等十六件事），
**已内含同一套自升级机制，装了主体仓的不用再装本仓**。
本仓给只想要自升级的人，或给其他支持技能的智能体用——
把「Muse」换成你智能体的名字，机制不变（其他智能体未实测，方法可迁移）。

与其他补强仓并用时，记忆分层、触发召回和预算交给
[`muse-memory-system`](https://github.com/erick-hj010/muse-memory-system)，技能准入、路由和退休交给
[`skill-vault`](https://github.com/erick-hj010/skill-vault)。本仓只负责能力缺口、候选审计、
主人审批和升级验收；一次性事实写入记忆，不在本仓建立技能条目。

## 仓库结构

```text
muse-self-upgrade/
├── SKILL.md                        # 正本，写给 Muse 的执行手册
├── references/
│   ├── capability-ledger.md        # 能力台账模板（cap 版本、问题清单、否决记录）
│   ├── report-template.md          # 五段报告模板
│   └── candidate-audit.md          # 候选审计检查单
├── examples/
│   └── self-upgrade-report.md      # 脱敏报告样例
├── README.md / README.en.md / README.ja.md
├── CHANGELOG.md
└── LICENSE
```

## 说明

技能正本 SKILL.md 为中文；Muse 能读中文技能并以你的语言汇报。
英文、日文 README 由 AI 翻译、作者校对。

## 协议

MIT
