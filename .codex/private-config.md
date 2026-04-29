# teacher-ai 本机私有配置说明

公开提交只保存规则和说明；真实可用还依赖每台机器自己的私有配置。私有配置不要删除，也不要提交。

## 结论

- `.codex/AGENTS.md` 和 `.codex/rules/*.md`：可以提交，用来维护项目规则。
- `.codex/local/*.json`：本机私有配置，必须保留在目标机器项目目录下，但 Git 忽略。
- 任何 token、账号、密码、cookie、内网地址都只进本机私有配置，不进 GitHub。

“不同步”只表示不上传公开仓库，不表示从本机删除。

## Codex 私有配置

目标项目中建议使用：

```text
.codex/
  local/
    bug.local.json
```

Windows 和 Mac 都使用同一个相对路径；区别只在项目根目录位置不同。

Windows 示例：

```text
<windows-project-root>\teacher-ai\.codex\local\bug.local.json
```

Mac 示例：

```text
~/Projects/teacher-ai/.codex/local/bug.local.json
```

字段含义：

- `testApiBaseUrl`：测试环境 API 基址
- `swaggerJsonUrl`：Swagger JSON 地址
- `swaggerIndexUrl`：Swagger 页面地址
- `teacherAiServicesTestNote`：本机启动或测试备注
- `zentaoBaseUrl`：缺陷平台地址
- `usernameSource`：账号来源说明，不直接写明文账号
- `passwordSource`：密码来源说明，不直接写明文密码
- `zentaoToken`：本机 token；可以为空或从凭据管理器读取

## Git 忽略建议

项目根 `.gitignore` 应保留以下忽略规则：

```gitignore
.codex/local/
.codex/.dotnet/
.codex/memories/
.codex/tmp*.png
*.local.json
.env
.env.*
scripts/publish/config.env
scripts/publish/config.env.local
```

这些文件忽略后仍然可以留在本机项目目录中，agent 运行时照常读取。
