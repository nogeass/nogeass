# no geass inc.

> **[English](README.md)** | **[日本語](readme_ja.md)** | **[中文](readme_zh.md)**

[nogeass](https://github.com/nogeass) organization 의 최상위 README 입니다.

## no geass inc. 소개

**no geass inc.**(ノーギアス株式会社)는 일본 도쿄에 본사를 둔 AI 기술 전문 기업입니다.

최첨단 기술을 쫓는 것에 그치지 않고, 현장에서 사용할 수 있는 형태로 만들어 사회에 구현합니다.

- **사회 구현** — 첨단 AI를 실제로 사용할 수 있는 제품으로 승화
- **도전자 지원** — 뜻있는 팀을 전력으로 지원하며, 실패도 배움으로 전환
- **지속 가능한 페이스** — 무리하지 않고 적절한 페이스 설계로 성과를 창출
- **끊임없는 학습** — 인풋을 멈추지 않으며, 관련된 모든 분들에 대한 감사와 존경을 잊지 않음

공식 사이트: [nogeass.com](https://nogeass.com/ko)

## Gawain AI

**[Gawain AI](https://gawain.nogeass.com/ko)** 는 상품 이미지 1장으로 AI 생성 캐릭터가 상품을 프로모션하는 동영상을 자동 생성하는 서비스입니다.

<p>
  <img src="assets/gif/demo1_ko.gif" alt="Gawain AI 데모 1" width="240" />
  <img src="assets/gif/demo2_ko.gif" alt="Gawain AI 데모 2" width="240" />
</p>

## Gawain MCP Skills

**[Gawain MCP Skills](https://github.com/nogeass/gawain-mcp-skills)** 는 Gawain AI의 동영상 생성 기능을 Claude Code에 직접 통합하는 MCP(Model Context Protocol) 서버입니다.

빠른 설치:

```bash
claude mcp add gawain -- npx @gawain-ai/mcp-server
```

| 도구 | 용도 |
|------|------|
| `generate_video` | 동영상 생성 작업 제출 |
| `check_job_status` | 진행 상황 확인 및 동영상 URL 취득 |

자동 언어 감지(ja / en / zh / ko) 및 크로스 언어 동영상 생성을 지원합니다.

## Gawain Plugins

Gawain은 각 EC 플랫폼, CMS, SNS용 플러그인을 제공하고 있습니다.

| 플러그인 | 대상 플랫폼 | 언어 | 리포지토리 |
|----------|-------------|------|------------|
| gawain-wordpress-plugin | WordPress | PHP | [nogeass/gawain-wordpress-plugin](https://github.com/nogeass/gawain-wordpress-plugin) |
| gawain-shopify-plugin | Shopify | TypeScript | [nogeass/gawain-shopify-plugin](https://github.com/nogeass/gawain-shopify-plugin) |
| gawain-base-plugin | 공통 기반 | TypeScript | [nogeass/gawain-base-plugin](https://github.com/nogeass/gawain-base-plugin) |
| gawain-amazon-plugin | Amazon | TypeScript | [nogeass/gawain-amazon-plugin](https://github.com/nogeass/gawain-amazon-plugin) |
| gawain-rakuten-plugin | Rakuten | TypeScript | [nogeass/gawain-rakuten-plugin](https://github.com/nogeass/gawain-rakuten-plugin) |
| gawain-stores-plugin | STORES | TypeScript | [nogeass/gawain-stores-plugin](https://github.com/nogeass/gawain-stores-plugin) |
| gawain-ebay-plugin | eBay | TypeScript | [nogeass/gawain-ebay-plugin](https://github.com/nogeass/gawain-ebay-plugin) |
| gawain-tiktok-plugin | TikTok | TypeScript | [nogeass/gawain-tiktok-plugin](https://github.com/nogeass/gawain-tiktok-plugin) |

---

## 기여 가이드

### Issue

누구나 Issue를 작성할 수 있습니다. 버그 보고, 기능 요청, 질문 등 편하게 올려주세요.

### Pull Request 제출 방법

**이 org에서는 「포크 경유 PR」을 필수로 하고 있습니다.** upstream 리포지토리에 직접 브랜치 생성 및 push는 불가합니다.

#### 절차

1. **Fork** — 대상 리포지토리를 자신의 계정에 포크
2. **Clone** — 포크한 리포지토리를 로컬에 클론
   ```bash
   git clone https://github.com/<your-account>/<repo>.git
   cd <repo>
   git remote add upstream https://github.com/nogeass/<repo>.git
   ```
3. **Branch** — 작업 브랜치를 생성
   ```bash
   git checkout -b feature/your-feature
   ```
4. **Commit** — 변경 사항을 커밋 (영어 커밋 메시지 권장)
   ```bash
   git add <files>
   git commit -m "Add: your feature description"
   ```
5. **Push** — 자신의 포크에 push
   ```bash
   git push origin feature/your-feature
   ```
6. **Pull Request** — GitHub에서 포크에서 upstream으로 PR 생성

#### PR 규칙

- PR은 반드시 **포크에서** 생성해 주세요 (upstream에 직접 브랜치 생성 불가)
- 머지에는 **Maintainers 팀 멤버 1명 이상의 approve**가 필요합니다
- approve 후 새로운 커밋을 push하면 **approve가 취소됩니다** (재리뷰 필요)
- CI (lint / test / build) 통과가 머지의 전제 조건입니다
- 미해결 리뷰 스레드가 있는 경우 머지할 수 없습니다

#### 커밋 메시지 규약

```
<type>: <subject>

<body> (선택)
```

type 예시: `Add`, `Fix`, `Update`, `Remove`, `Refactor`, `Docs`, `Test`

---

## Branch Protection Policy

각 리포지토리의 `main` (또는 `master`) 브랜치에는 다음 보호 규칙이 적용됩니다.

### PR 필수 + 리뷰 필수

- 머지에는 Pull Request가 필요 (직접 push 불가)
- Maintainers 팀의 1명 이상 approve가 필요
- approve 후 추가 push 시 승인 자동 취소 (Dismiss stale approvals)
- CODEOWNERS 리뷰 필수

### push 제한

- `main` / `master`로의 push는 Maintainers 팀만 가능
- Force push **금지**
- 브랜치 삭제 **금지**
- 관리자도 바이패스 불가 (Do not allow bypassing)

### CI 필수

- 머지 전 상태 체크 (lint / test / build) 통과 필요
- 머지 전 브랜치가 최신이어야 함

### 기타

- 대화 (리뷰 코멘트) 해결이 머지의 전제 조건
- 서명된 커밋 권장

### CODEOWNERS

각 리포지토리 루트에 `.github/CODEOWNERS`를 배치하여 모든 변경 사항이 Maintainers 팀의 리뷰 대상이 됩니다.

```
* @nogeass/maintainers
```

---

## 권한 설계

| 역할 | 권한 | 가능한 작업 |
|------|------|-------------|
| Maintainers | Write + Admin | 코드 리뷰, 머지, 브랜치 보호 설정 |
| Org 멤버 | Read / Triage | Issue 관리, 포크 경유 PR |
| 외부 사용자 | Read | Issue 작성, 포크 경유 PR |

- Org의 Base permission은 **Read**
- Write 권한은 **Maintainers 팀에만** 부여
- 외부 콜라보레이터에게 Write를 부여하지 않음

---

## Self-hosted Runner 관련 주의사항

Public 리포지토리에서 self-hosted runner를 사용할 경우 포크 PR에서 악의적인 코드가 실행될 위험이 있습니다.

- 포크 PR에서는 **GitHub-hosted runner만** 사용
- Self-hosted runner (GPU 서버 등)는 **신뢰할 수 있는 브랜치 및 멤버만** 실행
- `pull_request_target` 사용은 원칙적으로 금지

---

## License

All rights reserved. (C) no geass inc.
