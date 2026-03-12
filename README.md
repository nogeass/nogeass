# no geass inc.

> **[日本語](readme_ja.md)** | **[한국어](readme_ko.md)** | **[中文](readme_zh.md)**

Top-level README for the [nogeass](https://github.com/nogeass) organization.

## About no geass inc.

**no geass inc.** (ノーギアス株式会社) is an AI technology company based in Tokyo, Japan.

We don't just chase cutting-edge technology — we turn it into practical, real-world solutions and see it through to full implementation.

- **Practical Innovation** — Transform advanced AI into products that work in the real world
- **Supporting Challengers** — Back ambitious teams and convert setbacks into learning opportunities
- **Sustainable Pace** — Design workflows that deliver results through appropriate pacing, not brute force
- **Continuous Learning** — Never stop growing; maintain gratitude and respect for everyone involved

Official website: [nogeass.com](https://nogeass.com/en)

## Gawain AI

**[Gawain AI](https://gawain.nogeass.com/en)** is a service that automatically generates promotional videos featuring AI-generated characters from just a single product image.

<p>
  <img src="assets/gif/demo1_en.gif" alt="Gawain AI Demo 1" width="240" />
  <img src="assets/gif/demo2_en.gif" alt="Gawain AI Demo 2" width="240" />
</p>

## Gawain MCP Skills

**[Gawain MCP Skills](https://github.com/nogeass/gawain-mcp-skills)** is an MCP (Model Context Protocol) server that integrates Gawain AI's video generation capabilities directly into Claude Code.

Quick install:

```bash
claude mcp add gawain -- npx @gawain-ai/mcp-server
```

| Tool | Purpose |
|------|---------|
| `generate_video` | Submit video generation jobs |
| `check_job_status` | Monitor progress and retrieve video URLs |

Supports automatic language detection (ja / en / zh / ko) and cross-language video generation.

## Gawain Plugins

Gawain provides plugins for various e-commerce platforms, CMS, and social media.

| Plugin | Platform | Language | Repository |
|--------|----------|----------|------------|
| gawain-wordpress-plugin | WordPress | PHP | [nogeass/gawain-wordpress-plugin](https://github.com/nogeass/gawain-wordpress-plugin) |
| gawain-shopify-plugin | Shopify | TypeScript | [nogeass/gawain-shopify-plugin](https://github.com/nogeass/gawain-shopify-plugin) |
| gawain-base-plugin | Common base | TypeScript | [nogeass/gawain-base-plugin](https://github.com/nogeass/gawain-base-plugin) |
| gawain-amazon-plugin | Amazon | TypeScript | [nogeass/gawain-amazon-plugin](https://github.com/nogeass/gawain-amazon-plugin) |
| gawain-rakuten-plugin | Rakuten | TypeScript | [nogeass/gawain-rakuten-plugin](https://github.com/nogeass/gawain-rakuten-plugin) |
| gawain-stores-plugin | STORES | TypeScript | [nogeass/gawain-stores-plugin](https://github.com/nogeass/gawain-stores-plugin) |
| gawain-ebay-plugin | eBay | TypeScript | [nogeass/gawain-ebay-plugin](https://github.com/nogeass/gawain-ebay-plugin) |
| gawain-tiktok-plugin | TikTok | TypeScript | [nogeass/gawain-tiktok-plugin](https://github.com/nogeass/gawain-tiktok-plugin) |

---

## Contribution Guide

### Issues

Anyone can create issues. Bug reports, feature requests, and questions are all welcome.

### How to Submit a Pull Request

**This org requires PRs via fork.** Direct branch creation / push to upstream repos is not allowed.

#### Steps

1. **Fork** — Fork the target repository to your account
2. **Clone** — Clone your fork locally
   ```bash
   git clone https://github.com/<your-account>/<repo>.git
   cd <repo>
   git remote add upstream https://github.com/nogeass/<repo>.git
   ```
3. **Branch** — Create a working branch
   ```bash
   git checkout -b feature/your-feature
   ```
4. **Commit** — Commit your changes (English commit messages recommended)
   ```bash
   git add <files>
   git commit -m "Add: your feature description"
   ```
5. **Push** — Push to your fork
   ```bash
   git push origin feature/your-feature
   ```
6. **Pull Request** — Create a PR from your fork to upstream on GitHub

#### PR Rules

- PRs must be created **from a fork** (you cannot create branches on upstream)
- Merge requires **at least 1 approve from a Maintainers team member**
- Pushing new commits after approval **resets the approval** (re-review required)
- CI (lint / test / build) must pass before merge
- Unresolved review threads block merge

#### Commit Message Convention

```
<type>: <subject>

<body> (optional)
```

Type examples: `Add`, `Fix`, `Update`, `Remove`, `Refactor`, `Docs`, `Test`

---

## Branch Protection Policy

The `main` (or `master`) branch of each repository has the following protection rules.

### PR Required + Review Required

- Merge requires a Pull Request (no direct push)
- At least 1 approve from the Maintainers team required
- Approvals are dismissed on new pushes (Dismiss stale approvals)
- CODEOWNERS review is required

### Push Restrictions

- Push to `main` / `master` is restricted to the Maintainers team only
- Force push is **prohibited**
- Branch deletion is **prohibited**
- Admins cannot bypass (Do not allow bypassing)

### CI Required

- Status checks (lint / test / build) must pass before merge
- Branch must be up to date before merge

### Other

- Conversation resolution is required before merge
- Signed commits are recommended

### CODEOWNERS

Each repository has `.github/CODEOWNERS` at the root, making all changes subject to Maintainers team review.

```
* @nogeass/maintainers
```

---

## Permission Design

| Role | Permission | Capabilities |
|------|-----------|-------------|
| Maintainers | Write + Admin | Code review, merge, branch protection settings |
| Org members | Read / Triage | Issue management, PRs via fork |
| External users | Read | Issue creation, PRs via fork |

- Org base permission is **Read**
- Write permission is granted to **Maintainers team only**
- External collaborators are not granted Write access

---

## Self-hosted Runner Notice

When using self-hosted runners with public repositories, there is a risk of malicious code execution from fork PRs.

- Fork PRs use **GitHub-hosted runners only**
- Self-hosted runners (GPU servers, etc.) are restricted to **trusted branches and members only**
- Use of `pull_request_target` is prohibited in principle

---

## License

All rights reserved. (C) no geass inc.
