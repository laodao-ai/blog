---
title: "AI 全程写代码，人还要管什么？"
slug: "flow-overview"
date: 2026-11-27
draft: false
summary: "AI 写代码时，我为什么还要守在旁边一步步提醒？我用一个告警需求把 SDFlow 的六个步骤串起来，讲每次交接留下什么依据，人只在设计门之前和验收归档之后出场，中间的实现与评审交给流程自动推进，最后说说它在嵌入式、后端和前端项目里怎样边用边改。"
tags: ["AI编程", "AI开发工作流", "SDFlow", "人机协作", "规格驱动开发", "代码评审", "OpenSpec", "项目复盘"]
categories: ["AI 开发工作流"]
series: ["sdflow"]
series_order: 7
hero_image: "cover.jpg"
github_url: "https://github.com/laodao-ai/demo-temp-monitor"
github_label: "示例项目 demo-temp-monitor"
---

六个步骤都跑通了，我还是得守在旁边，一步步提醒 AI 往下做。

AI 全程写代码，人到底还要管什么？

视频里我用一个告警需求，把 SDFlow 的六个步骤串起来，讲每次交接留下什么依据，人在哪两处出场，以及这套流程怎样在真实项目里边用边改。

视频：[B站 · AI 全程写代码，人还要管什么？](https://www.bilibili.com/video/BV13P17zYE6M/) · [YouTube](https://youtu.be/Hzra4HZqQK4)

## 视频里聊了什么

### 1、工作流是边用边改出来的（01:15）

- 最初是 OpenSpec 管规格，Superpowers 管计划、实现和测试，gstack 管评审，靠我写提示词一步步接起来。
- 每完成一步，我还得告诉 AI 下一步做什么，于是我把反复说的提示词整理成 skill，再把有用的做法吸收进来，比如 Matt Pocock 的 grill-me。

### 2、六个步骤，每次交接都留依据（03:27）

- 六步是需求明确、规格编写、规格评审、代码实现、代码评审、收尾归档。我只跟一个需求点走：告警发出后，同一台设备多久才能再发一次。
- 每一步都留下文件：决策纪要、规格四件套、评审报告、任务单、验收与交接报告。
- 通知发多了，可以往前查是代码没按规格做，还是规格漏了讨论里的决定。

### 3、人来掌舵，AI 来执行（07:36）

- OpenAI 工程师在一篇文章里提到，真正稀缺的是人的时间和注意力。设计门之后，我用 sdflow-ship 把实现、代码评审和收尾连起来自动推进。
- 脚本读取报告和记录，判断每一步现在能不能继续。代码改过、评审对不上当前版本，就重跑；中断后重新调用，从记录的位置接着做。

### 4、人看报告，做决定（10:15）

- 我只在两处出场：设计门之前讨论需求、看规格评审报告、批准设计；验收归档之后看评审报告和交接报告。
- 推送失败要不要保证送到，是业务取舍，我选了只记日志。钉钉报错里带密钥，是落实已定要求，由 AI 去改。
- 没做的人工冒烟测试，交接报告写明了，接不接受由我定。

### 5、在真实项目里用，也在项目里改（12:28）

- 嵌入式、Go 后端和 React 前端三条线都在用，具体提效多少，我没有做对照统计。
- 项目里发现的问题，就拿来改流程。比如告警示例里一条决定没写进规格，我要加一项双向核对，专门查这种遗漏。

## 我的做法

1. 每一步都留下文件作依据，下一步、换会话接手和出问题回查，都靠这些文件。
2. 人只在两处出场：设计门之前一起定规格并批准设计，验收归档之后看报告决定下一步，中间交给流程自动推进。
3. 项目里发现的问题，用来改流程；检查留还是减，按复盘记录定。

## 链接

- [示例项目](https://github.com/laodao-ai/demo-temp-monitor)
- [SDFlow](https://github.com/laodao-ai/sdflow-skills)
- [OpenSpec](https://github.com/Fission-AI/OpenSpec)
- [Superpowers](https://github.com/obra/superpowers)
- [gstack](https://github.com/garrytan/gstack)
- [Matt Pocock 的 skills（grill-me）](https://github.com/mattpocock/skills)
- [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)，Ryan Lopopolo，OpenAI，2026-02-11
