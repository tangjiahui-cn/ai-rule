# ai-rule

约束 AI 生成质量最佳规则总结。从日常开发中 AI 频繁失控的问题中总结得出，每条规则解决一类问题。

## 如何使用？

### 方法一：手动复制

将 rule.md 内容复制到自己的项目规则中（通常是 AGENTS.md）。

### 方法二：AI 添加

对 AI 提问：

```shell
使用此命令拉取规则文本，并添加到本地项目规则中。
命令：curl -s https://raw.githubusercontent.com/tangjiahui-cn/ai-rule/master/rule.md
```

## 规则文档

- [决策边界](./docs/decision_boundary.md)
- [执行边界](./docs/execution_boundary.md)