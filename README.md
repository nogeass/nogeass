# nogeass

[nogeass](https://github.com/nogeass) organization のトップレベル README です。

## nogeass について

**ノーギアス株式会社** は AI 技術特化の企業です。
公式サイト: https://nogeass.com/

## Gawain AI

**Gawain AI（ガウェイン AI）** は、商品画像 1 枚から AI 生成キャラクターが商品をプロモーションする動画を自動生成するサービスです。

[![Gawain AI Demo 1](https://img.youtube.com/vi/Z534T40GwZ8/0.jpg)](https://www.youtube.com/shorts/Z534T40GwZ8)
[![Gawain AI Demo 2](https://img.youtube.com/vi/iYdspkLgNCU/0.jpg)](https://www.youtube.com/shorts/iYdspkLgNCU)

## Gawain Plugins

Gawain は各 EC プラットフォーム・CMS・SNS 向けのプラグインを提供しています。

| プラグイン | 対象プラットフォーム | 言語 | リポジトリ |
|---|---|---|---|
| gawain-base-plugin | 共通基盤 | TypeScript | https://github.com/nogeass/gawain-base-plugin |
| gawain-amazon-plugin | Amazon | TypeScript | https://github.com/nogeass/gawain-amazon-plugin |
| gawain-rakuten-plugin | 楽天 | TypeScript | https://github.com/nogeass/gawain-rakuten-plugin |
| gawain-shopify-plugin | Shopify | TypeScript | https://github.com/nogeass/gawain-shopify-plugin |
| gawain-stores-plugin | STORES | TypeScript | https://github.com/nogeass/gawain-stores-plugin |
| gawain-ebay-plugin | eBay | TypeScript | https://github.com/nogeass/gawain-ebay-plugin |
| gawain-wordpress-plugin | WordPress | PHP | https://github.com/nogeass/gawain-wordpress-plugin |
| gawain-tiktok-plugin | TikTok | TypeScript | https://github.com/nogeass/gawain-tiktok-plugin |

---

## コントリビューションガイド

### Issue

Issue は誰でも起票できます。バグ報告・機能要望・質問など、お気軽にどうぞ。

### Pull Request の出し方

**このorg では「フォーク経由の PR」を必須としています。** upstream リポジトリへの直接ブランチ作成・push はできません。

#### 手順

1. **Fork** — 対象リポジトリを自分のアカウントにフォーク
2. **Clone** — フォークしたリポジトリをローカルにクローン
   ```bash
   git clone https://github.com/<your-account>/<repo>.git
   cd <repo>
   git remote add upstream https://github.com/nogeass/<repo>.git
   ```
3. **Branch** — 作業ブランチを切る
   ```bash
   git checkout -b feature/your-feature
   ```
4. **Commit** — 変更をコミット（コミットメッセージは英語推奨）
   ```bash
   git add <files>
   git commit -m "Add: your feature description"
   ```
5. **Push** — 自分のフォークに push
   ```bash
   git push origin feature/your-feature
   ```
6. **Pull Request** — GitHub 上でフォークから upstream へ PR を作成

#### PR のルール

- PR は必ず **フォークから** 作成してください（upstream に直接ブランチは作れません）
- マージには **Maintainers チームのメンバー 1 名以上の approve** が必要です
- approve 後に新しいコミットを push した場合、**approve は取り消されます**（再レビューが必要）
- CI（lint / test / build）が通っていることがマージの前提条件です
- レビューコメントの未解決スレッドがある場合、マージできません

#### コミットメッセージ規約

```
<type>: <subject>

<body>(任意)
```

type の例: `Add`, `Fix`, `Update`, `Remove`, `Refactor`, `Docs`, `Test`

---

## Branch Protection Policy

各リポジトリの `main`（または `master`）ブランチには以下の保護ルールが適用されています。

### PR 必須 + レビュー必須

- マージには必ず Pull Request が必要（直接 push 不可）
- Maintainers チームによる 1 名以上の approve が必要
- approve 後の追加 push で承認は自動取り消し（Dismiss stale approvals）
- CODEOWNERS によるレビューが必須

### push 制限

- `main` / `master` への push は Maintainers チームのみに制限
- Force push は **禁止**
- ブランチ削除は **禁止**
- 管理者であってもバイパス不可（Do not allow bypassing）

### CI 必須

- マージ前にステータスチェック（lint / test / build）の通過が必要
- マージ前にブランチが最新であることが必要

### その他

- 会話（レビューコメント）の解決がマージの前提条件
- 署名付きコミットを推奨

### CODEOWNERS

各リポジトリのルートに `.github/CODEOWNERS` を配置し、全変更を Maintainers チームのレビュー対象としています。

```
* @nogeass/maintainers
```

---

## 権限設計

| ロール | 権限 | できること |
|---|---|---|
| Maintainers | Write + Admin | コードレビュー、マージ、ブランチ保護設定 |
| Org メンバー | Read / Triage | Issue 管理、フォーク経由の PR |
| 外部ユーザー | Read | Issue 起票、フォーク経由の PR |

- Org の Base permission は **Read**
- Write 権限は **Maintainers チームのみ**に付与
- 外部コラボレータに Write は付与しない

---

## Self-hosted Runner に関する注意

Public リポジトリで self-hosted runner を使用する場合、フォーク PR から悪意あるコードが実行されるリスクがあります。

- フォーク PR では **GitHub-hosted runner のみ** を使用
- Self-hosted runner（GPU サーバー等）は **信頼済みブランチ・メンバーのみ** で実行
- `pull_request_target` の使用は原則禁止

---

## License

All rights reserved. (C) nogeass Inc.
