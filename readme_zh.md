# no geass inc.

> **[English](README.md)** | **[日本語](readme_ja.md)** | **[한국어](readme_ko.md)**

[nogeass](https://github.com/nogeass) organization 的顶级 README。

## 关于 no geass inc.

**no geass inc.**（ノーギアス株式会社）是一家总部位于日本东京的 AI 技术专业企业。

我们不仅追求前沿技术，更将其转化为实际可用的产品，并贯彻到社会实装。

- **社会实装** — 将先进 AI 升华为切实可用的产品
- **支持挑战者** — 全力支持有志之士，将失败转化为学习机会
- **可持续节奏** — 不依靠蛮力，通过合理的节奏设计创造成果
- **持续学习** — 永不停止输入，对所有相关人员保持感恩与尊重

官方网站：[nogeass.com](https://nogeass.com/zh)

## Gawain AI

**[Gawain AI](https://gawain.nogeass.com/zh)** 是一项通过一张商品图片自动生成 AI 角色推广商品视频的服务。

<p>
  <img src="assets/gif/demo1_zh.gif" alt="Gawain AI 演示 1" width="240" />
  <img src="assets/gif/demo2_zh.gif" alt="Gawain AI 演示 2" width="240" />
</p>

## Gawain MCP Skills

**[Gawain MCP Skills](https://github.com/nogeass/gawain-mcp-skills)** 是将 Gawain AI 的视频生成功能直接集成到 Claude Code 的 MCP（Model Context Protocol）服务器。

快速安装：

```bash
claude mcp add gawain -- npx @gawain-ai/mcp-server
```

| 工具 | 用途 |
|------|------|
| `generate_video` | 提交视频生成任务 |
| `check_job_status` | 查看进度并获取视频 URL |

支持自动语言检测（ja / en / zh / ko）和跨语言视频生成。

## Gawain Plugins

Gawain 为各大电商平台、CMS 和社交媒体提供插件。

| 插件 | 目标平台 | 语言 | 仓库 |
|------|----------|------|------|
| gawain-wordpress-plugin | WordPress | PHP | [nogeass/gawain-wordpress-plugin](https://github.com/nogeass/gawain-wordpress-plugin) |
| gawain-shopify-plugin | Shopify | TypeScript | [nogeass/gawain-shopify-plugin](https://github.com/nogeass/gawain-shopify-plugin) |
| gawain-base-plugin | 公共基础 | TypeScript | [nogeass/gawain-base-plugin](https://github.com/nogeass/gawain-base-plugin) |
| gawain-amazon-plugin | Amazon | TypeScript | [nogeass/gawain-amazon-plugin](https://github.com/nogeass/gawain-amazon-plugin) |
| gawain-rakuten-plugin | 乐天 | TypeScript | [nogeass/gawain-rakuten-plugin](https://github.com/nogeass/gawain-rakuten-plugin) |
| gawain-stores-plugin | STORES | TypeScript | [nogeass/gawain-stores-plugin](https://github.com/nogeass/gawain-stores-plugin) |
| gawain-ebay-plugin | eBay | TypeScript | [nogeass/gawain-ebay-plugin](https://github.com/nogeass/gawain-ebay-plugin) |
| gawain-tiktok-plugin | TikTok | TypeScript | [nogeass/gawain-tiktok-plugin](https://github.com/nogeass/gawain-tiktok-plugin) |

---

## 贡献指南

### Issue

任何人都可以创建 Issue。欢迎提交 Bug 报告、功能需求和问题。

### Pull Request 提交方法

**本 org 要求通过 Fork 提交 PR。** 不允许在 upstream 仓库直接创建分支或 push。

#### 步骤

1. **Fork** — 将目标仓库 Fork 到自己的账户
2. **Clone** — 将 Fork 的仓库克隆到本地
   ```bash
   git clone https://github.com/<your-account>/<repo>.git
   cd <repo>
   git remote add upstream https://github.com/nogeass/<repo>.git
   ```
3. **Branch** — 创建工作分支
   ```bash
   git checkout -b feature/your-feature
   ```
4. **Commit** — 提交更改（推荐使用英文提交信息）
   ```bash
   git add <files>
   git commit -m "Add: your feature description"
   ```
5. **Push** — Push 到自己的 Fork
   ```bash
   git push origin feature/your-feature
   ```
6. **Pull Request** — 在 GitHub 上从 Fork 向 upstream 创建 PR

#### PR 规则

- PR 必须**从 Fork** 创建（不能在 upstream 直接创建分支）
- 合并需要 **Maintainers 团队成员 1 人以上的 approve**
- approve 后推送新提交，**approve 将被取消**（需要重新审查）
- CI（lint / test / build）通过是合并的前提条件
- 存在未解决的审查线程时无法合并

#### 提交信息规范

```
<type>: <subject>

<body>（可选）
```

type 示例：`Add`、`Fix`、`Update`、`Remove`、`Refactor`、`Docs`、`Test`

---

## Branch Protection Policy

各仓库的 `main`（或 `master`）分支适用以下保护规则。

### PR 必须 + 审查必须

- 合并需要 Pull Request（不允许直接 push）
- 需要 Maintainers 团队 1 人以上的 approve
- approve 后追加 push 时自动取消审批（Dismiss stale approvals）
- CODEOWNERS 审查为必须

### push 限制

- 向 `main` / `master` 的 push 仅限 Maintainers 团队
- Force push **禁止**
- 分支删除 **禁止**
- 管理员也不能绕过（Do not allow bypassing）

### CI 必须

- 合并前需要通过状态检查（lint / test / build）
- 合并前分支必须是最新的

### 其他

- 对话（审查评论）解决是合并的前提条件
- 推荐使用签名提交

### CODEOWNERS

各仓库根目录配置 `.github/CODEOWNERS`，使所有更改都成为 Maintainers 团队的审查对象。

```
* @nogeass/maintainers
```

---

## 权限设计

| 角色 | 权限 | 可执行操作 |
|------|------|------------|
| Maintainers | Write + Admin | 代码审查、合并、分支保护设置 |
| Org 成员 | Read / Triage | Issue 管理、通过 Fork 的 PR |
| 外部用户 | Read | 创建 Issue、通过 Fork 的 PR |

- Org 的 Base permission 为 **Read**
- Write 权限仅授予 **Maintainers 团队**
- 不向外部协作者授予 Write 权限

---

## Self-hosted Runner 注意事项

在 Public 仓库中使用 self-hosted runner 时，存在从 Fork PR 执行恶意代码的风险。

- Fork PR 仅使用 **GitHub-hosted runner**
- Self-hosted runner（GPU 服务器等）仅限**可信分支和成员**执行
- 原则上禁止使用 `pull_request_target`

---

## License

All rights reserved. (C) no geass inc.
