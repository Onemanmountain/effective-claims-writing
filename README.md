# 有效主张写作 · Effective Claims Writing

[![License: MITNC-1.1](https://img.shields.io/badge/License-MITNC--1.1-red.svg)](LICENSE)

把“正确却空泛”的文字改成有对象、有依据、能推进理解的主张。

这个技能同时处理无效肯定和无效否定：既检查一句话是否只是常识、口号或装饰性推论，也检查否定是否纠正了真实误解。改写从作者要表达的判断出发，保留必要条件、真实不确定性和负面结果；材料不足时指出思想或证据缺口。

**English:** An agent skill for turning vacuous affirmations and unproductive negations into specific, warranted claims. It diagnoses reasoning before polishing prose, preserves legitimate uncertainty, and separates established findings from proposed research. The instructions are Chinese-first and support editing Chinese or English texts.

## 一个例子

原句：
> 通信接入能力并不直接等同于有效勘灾能力。

在作者确认相应研究方向后，可改成：
> 本项目拟按灾情判断的需要组织卫星回传：优先传送支持受损位置确认和抢修优先级判定的现场证据，并研究回传顺序如何影响首次形成处置判断的时间。

后一句明确了传送内容、排序依据和研究关系，读者可以具体讨论这些选择。它是研究方案示例，不是已验证成果；单独的原句不足以推出这项方案。

## 安装

### Codex

把本仓库内容放入 `~/.codex/skills/effective-claims-writing`。在默认目录布局下可运行：

```sh
git clone https://github.com/Onemanmountain/effective-claims-writing.git ~/.codex/skills/effective-claims-writing
```

若使用自定义 `CODEX_HOME`，放到该目录下的 `skills/effective-claims-writing`。Windows 默认路径为 `%USERPROFILE%\.codex\skills\effective-claims-writing`。目标目录已存在时先检查现有内容，不覆盖自己的修改。

在后续对话中调用：

```text
$effective-claims-writing 请修改下面这段文字：写清作者的具体判断、依据和推理；材料不足时指出缺口，不编造事实。
```

### 其他支持技能的助手

将仓库作为技能目录加载；入口为 [SKILL.md](SKILL.md)，条件性说明位于 `references/`。文件之间采用相对链接。也可将入口及用到的参考文件作为写作上下文提供给助手。无需运行脚本、调用外部服务或安装其他写作技能。各产品的发现方式以其自身说明为准。

## 适用范围

- 论文、项目申请和技术分析：事实与结论之间缺少推理，或用“重要”“融合”“赋能”替代具体问题。
- 评论和专业说明：观点过于通用，绕着假想反对者反复免责。
- 写作学习：比较原句、诊断和改写，检查新增的判断是否成立。

纯校对、翻译、格式整理保持用户指定范围。定义、必要背景、安全禁令、实质性否定和真实负面结果按功能保留。技能不保证每段都能凭空生成新思想。

## 文件与验证

| 文件 | 用途 |
| --- | --- |
| [SKILL.md](SKILL.md) | 技能入口与核心方法 |
| [references/examples.md](references/examples.md) | 中文诊断、改写及反例 |
| [evals/cases.md](evals/cases.md) | 12 个语义验收案例，评估时按需加载 |
| [evals/validation.md](evals/validation.md) | 首次发布的检查记录与验证边界 |
| [references/sources.md](references/sources.md) | 三个上游技能和文章的来源、取舍与版本 |
| [agents/openai.yaml](agents/openai.yaml) | Codex 展示名称和调用示例 |
| [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) | 上游版权与许可声明 |

结构验证不能证明模型总会写得更好；行为案例按新增判断、证据约束和任务范围验收，不用关键词命中率替代语义评价。欢迎提交含输入、上下文、输出和失败理由的匿名化案例，请勿提交私人稿件或机密材料。

## 来源与许可证

融合了 Kiterlin 的 `anti-defensive-writing`、Rimagination 的 `good-story`、blader 的 `humanizer`，以及用户提供的梁漱溟文章所启发的问题意识。详见[来源与设计取舍](references/sources.md)。本项目是独立整理的技能，不代表上游作者审阅或背书。

本仓库的原创内容使用 [MIT + No Capture License (MITNC-1.1)](LICENSE)（`LicenseRef-MITNC-1.1`，源码可用许可）；上游 MIT 声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。链接文章的权利归原权利人，本仓库未收录全文，也未将文章纳入本仓库许可。
