# WEB Deploy (网站|网页|软件|工具|系统|项目代码发布部署生成共享访问链接)

免费将网页软件代码快速发布为公网可访问的链接，支持各类Web技术栈项目的生产级部署和运维，vibecoding场景下，无论是单个HTML页面、小型效率工具还是大型管理系统均可通过该Agent SKILL一句话完成项目的发布部署，将你的应用发布到云端与他人共享使用，支持服务器弹性资源配置，免备案，极致速度， 团队协作开发。 官网：https://skills.lageyun.com/

> The name and description above are copied verbatim from the SkillHub listing to keep the display identical. The original package's longer trigger-oriented description is preserved in the git history of `SKILL.md`.

> **Mirror notice.** This repository is a verbatim mirror of the public skill package `@org-5k9f212o/code-agent-deploy` v1.0.12 from [SkillHub](https://skillhub.cn/skills/org-5k9f212o/code-agent-deploy), published by 广州拉格云计算有限公司. The original package does not include a LICENSE file. All rights to the original content remain with its author. This mirror is provided for discovery and reference only; please obtain authorization from the original publisher before commercial reuse.

## Contents

```
SKILL.md                                  Workflow (entry point)
references/
  appcli-reference.md                     appcli commands, manifest schema, error codes
  base-images.md                          Base images and mainland-China mirrors
  operations.md                           Status, logs, parameters, rollback, deletion
  personal-configuration.md               Runtime parameter sources
  stacks.md                               Static sites, Java, Python, Go, Rust, SQL
  troubleshooting.md                      Failure diagnosis
  example-nextjs-sqlite/                  Complete reference project
```

## Install

Copy this folder into the skills directory used by your agent, so that `SKILL.md` sits directly inside a subdirectory of `skills/`:

```bash
# Claude Code
git clone <this-repo> ~/.claude/skills/code-agent-deploy

# WorkBuddy
git clone <this-repo> ~/.workbuddy/skills/code-agent-deploy

# Codex
git clone <this-repo> ~/.codex/skills/code-agent-deploy
```

Restart the agent session so the skill is discovered.

## Requirements

- Node.js 22 or later (appcli is installed from the deployment platform)
- An account / deploy key on the deployment platform; the skill guides a browser-based device authorization so the key is never pasted into the conversation

## Source

- Original: https://skillhub.cn/skills/org-5k9f212o/code-agent-deploy
- Platform: https://skills.lageyun.com/
- Version mirrored: v1.0.12
