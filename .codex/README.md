# teacher-ai Codex 配置

这个目录存放 teacher-ai 项目级 Codex 规则和本机私有配置说明。

## 目录结构

```text
.codex/
  AGENTS.md
  rules/
    communication-rules.md
    coding-rules.md
    testing-rules.md
    project-governance.md
    mcp-output-rules.md
    requirements-and-prototype.md
  local/
    *.json
  README.md
  private-config.md
```

## 生效规则

- `.codex/AGENTS.md` 是本目录内的项目规则入口。
- `.codex/rules/*.md` 是 teacher-ai 项目规则正文。
- `.codex/local/*.json` 是本机私有配置，保留在 Windows / Mac 各自机器上，不提交。

如果需要 Codex 自动发现项目规则，而当前工具只识别仓库根目录 `AGENTS.md`，可以在根目录放一个极简入口引用 `.codex/AGENTS.md`；但 teacher-ai 规则正文仍统一维护在 `.codex` 下。

## 本机私有配置

规则文件只解决 agent 行为约束；真实测试环境、缺陷平台、MCP、账号来源等仍然要在每台机器本地配置。

参考：

- `private-config.md`：Windows / Mac 本机私有配置位置和步骤

本机私有配置要保留在目标机器上，但不要提交 GitHub。

## Git 忽略

根目录 `.gitignore` 应只忽略 `.codex/local/`、`.codex/.dotnet/`、`.codex/memories/`、临时截图等私有或运行态内容，不要忽略整个 `.codex`。

忽略规则已维护在项目根 `.gitignore`。
