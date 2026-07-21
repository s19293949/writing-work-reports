# Writing Work Reports

一个用于整理中文周报和月报的 [Codex Skill](https://learn.chatgpt.com/docs/build-skills)。它将日报和工作记录作为输入材料，按项目或工作主题合并重复事项，清理日期、进度和工时，并生成可直接使用的正式报告。

## 功能

- 将日报、周记录或零散工作笔记整理为周报或月报
- 按项目、职责或工作主题归类，不按日期简单拼接
- 合并重复事项，同时保留调研、开发、测试、上线等不同阶段
- 默认移除日期、进度、百分比、工时和耗时
- 保守润色原始记录，不虚构人员、数据、成果或状态
- 使用固定、简洁的中文报告格式

## 安装

将仓库克隆到 Codex 的个人 skills 目录：

```bash
mkdir -p ~/.agents/skills
git clone https://gitee.com/jbj721/writing-work-reports.git \
  ~/.agents/skills/writing-work-reports
```

Codex 会自动发现 skill；如果没有显示，请重新启动 Codex。

## 使用

在 Codex 中直接引用 skill，并提供日报、工作记录或已有周报：

```text
请使用 $writing-work-reports 将以下工作记录整理为周报：

7 月 1 日
1.完成接口联调（进度 100%，工时 3h）
2.修复登录异常问题（工时 2h）
```

也可以整理月报：

```text
请使用 $writing-work-reports 将以下四周工作记录合并为月报：
……
```

## 输出格式

```text
1.工作主题

·事项小标题：具体工作内容。

2.另一工作主题

·事项小标题：具体工作内容。
```

默认只输出报告正文。需要保留日期、进度或工时时，请在请求中明确说明。

## 项目结构

```text
writing-work-reports/
├── SKILL.md
├── README.md
└── agents/
    └── openai.yaml
```

- `SKILL.md`：skill 的触发条件和处理规则。
- `agents/openai.yaml`：Codex 界面展示信息和默认调用提示。
