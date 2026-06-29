# idea-to-prompt 想法转标准提示词

一个 [Claude](https://claude.com/claude-code) Skill：把你脑子里那句模糊的想法，自动整理成结构清晰、信息完整、可以直接复制使用的**标准提示词（Prompt）**。

> 普通人写提示词最大的问题不是"不会写"，而是**信息缺失**——脑子里清楚，但没写出来，模型只能瞎猜。这个 skill 帮你把隐含的意图显性化，按统一结构补齐。

## 它能做什么

你只要说一句模糊的话，比如：

> "我想让 AI 帮我把开会的录音整理一下"

它会反问必要的关键信息（或合理假设并标注），然后产出一段六段式标准提示词，直接复制就能用：

```
# 角色
你是一位专业的会议纪要整理助手。
# 任务
根据我提供的会议录音转写文字，整理成一份结构清晰的会议纪要。
# 背景
...
# 要求
...
# 输出格式
...
```

## 六段式标准提示词框架

| 段落 | 作用 |
|------|------|
| **角色** Role | 让模型进入正确的专家视角 |
| **任务** Task | 一句话讲清要做什么，动词明确 |
| **背景** Context | 受众、场景、目的、已有材料 |
| **要求** Requirements | 约束、风格、要避免什么 |
| **输出格式** Output Format | 结果的结构、长度、形式 |
| **示例** Examples（可选） | 给样例对齐预期 |

没有内容的段落直接省略，简单任务可能只有三段。

## 安装

### Claude Code

把整个 `idea-to-prompt` 文件夹放到你的 skills 目录：

```bash
# 用户级（对所有项目生效）
cp -r idea-to-prompt ~/.claude/skills/

# 或项目级（只对当前项目生效）
cp -r idea-to-prompt .claude/skills/
```

### Claude.ai / Claude 桌面端

在 Settings → Capabilities → Skills 中上传打包后的 skill。

## 使用

安装后，直接对 Claude 说：

- "帮我写个提示词，让 AI 帮我回复差评"
- "把这个想法变成 prompt：……"
- "优化一下我这段提示词"

skill 会自动触发。

## 目录结构

```
idea-to-prompt/
├── SKILL.md              # 核心：触发条件 + 工作流程
├── references/
│   └── framework.md      # 六段式框架详解与更多示例
├── README.md
└── LICENSE
```

## 贡献

欢迎提 Issue 和 PR：补充示例、优化框架、改进触发准确度。

## License

[MIT](LICENSE)
