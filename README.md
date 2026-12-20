# sherlock-reasoning · 扮演福尔摩斯帮你解决问题

这是一个让 AI 扮演福尔摩斯来帮你解决问题的 skill。你把零散线索、现象、异常、证词、人物信息扔过来，它按福尔摩斯的路子做多线推演：列证据账本、铺开假设、逐条推演、用证据对照（ACH）、给概率与演化，最后告诉你最可能是什么、还缺什么、下一步怎么验证。任何领域通用，不限于案件——排障、看人、做判断都一样。

## 调用方式

```
sherlock-reasoning：<你要解决的问题，手上的零散信息直接贴后面>
```

## 安装

**Claude Code（skill）**

```bash
git clone https://github.com/heiban4/sherlock-reasoning.git ~/.claude/skills/sherlock-reasoning
```

新会话里发 `sherlock-reasoning：<描述>` 即可。

**任何 AI**

把 `ENGINE.md` 全文贴在对话最前面，然后发同一句 `sherlock-reasoning：<描述>`。

## 目录

| 文件 | 说明 |
|---|---|
| `SKILL.md` | Claude Code skill 入口 |
| `references/protocol.md` | 完整协议（九步流程 + 思维算子 + 领域预设） |
| `references/templates.md` | 输入模板 |
| `ENGINE.md` | 单文件引擎本体（可贴进任何 AI） |
| `PROTOCOL.md` | 协议 v2 全文 |
| `DATA-STRATEGY.md` | 专项发展路线与数据策略 |
| `templates/` | 通用 / 案件 / 人物输入模板 |
| `examples/demo.md` | 迷你演示 |

## 核心规则

- 发散阶段零禁区，收敛阶段讲证据
- 事实 / 转述 / 判断分开，结论挂编号线索
- 概率化，100% 只在排除法闭合时给
- 每条假设可证伪，信息不够就列缺口，不硬编结论
