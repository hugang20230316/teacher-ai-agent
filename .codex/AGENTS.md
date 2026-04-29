# teacher-ai Agent 入口规则

本文件是 teacher-ai 项目级 Codex 入口。所有 teacher-ai 相关 agent 规则统一维护在当前 `.codex` 目录下。

@rules/communication-rules.md
@rules/coding-rules.md
@rules/testing-rules.md
@rules/project-governance.md
@rules/mcp-output-rules.md
@rules/requirements-and-prototype.md

## 边界

- 本入口只引用当前 `.codex/rules/*.md`。
- 如果历史消息或外部入口引用了不存在的 `shared-rules/*`，直接以上述当前项目规则为准。
- 项目规则只约束 teacher-ai 仓库内的分析、编码、测试、发布和需求整理任务。
- 环境地址、账号、token、cookie、本机路径、命令审批历史和会话状态不得写入本文件。
