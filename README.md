# Codex Skills · 分支目录

本仓库收录为 Codex 编写或改写的 Skills。`main` 只放仓库目录和许可证；每个 Skill 单独放在 `skill/<名称>` 分支中。

## 目录

| 分支 | Skill 文件 | 用途 |
| --- | --- | --- |
| `skill/confirm-and-track` | `skills/confirm-and-track/SKILL.md` | 多步骤任务的范围梳理、计划、现有方案检查与进度跟踪 |
| `skill/github-ssh-upload` | `skills/github-ssh-upload/SKILL.md` | GitHub Git 传输优先复用 SSH 身份，并验证远端提交 |
| `skill/program-audit-report` | `skills/program-audit-report/SKILL.md` | 输出程序运行问题报告和非运行问题报告，并跟踪连续复查 |

## 使用

克隆所需分支，例如：

```bash
git clone --branch skill/program-audit-report git@github.com:gracilaria-none/codex-plugin.git
```

将分支中的 `skills/<名称>/SKILL.md` 放到 `~/.codex/skills/<名称>/SKILL.md`。Codex 在新会话中加载新安装的 Skill。

## 分支约定

- `main` 保留完整目录索引与许可证，不包含 Skill 源码。
- 每个 `skill/<名称>` 分支从 `main` 派生，只包含对应 Skill 及该分支的说明。
- 本仓库只收录自写或改写的 Skills，不包含下载的第三方插件或 Skills。
