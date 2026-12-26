# Logical Fabrics Skills

Logical Fabrics が各リポジトリへコピーして使う agent skill の正本です。

## Repo patrol

`.claude/skills/repo-patrol/` は plugin ではなく、各リポジトリへコピーして使う skill です。Claude Code の scheduled tasks で毎日リポジトリを巡回し、Dependabot の更新をまとめた PR を作って CI を見届け、30 日を過ぎた Issue / PR を閉じ、結果を Slack に投稿します。マージは人がします。導入手順は [docs/repo-patrol.md](docs/repo-patrol.md) にあります。

## implementation-workflow の廃止

以前このリポジトリで配っていた `implementation-workflow` plugin（planner / executor / auditor / learning-curator）は廃止しました。現行の Claude Code と Codex は、計画、実装、検証を組み込みの機能でこなせるためです。計画には各 host の plan mode を使い、独立レビューには Claude Code の `/code-review`、Codex の `/review` を使います。

インストール済みの場合は、次のように外してください。

```bash
claude plugin uninstall implementation-workflow@lf-skills
claude plugin marketplace remove lf-skills
```

Codex では `/plugins` の plugin browser で `implementation-workflow` を開き、Uninstall plugin を選びます。

## Repository Layout

```text
.claude/skills/repo-patrol/   コピー配布の skill
tests/repo-patrol/            repo-patrol の guard とスクリプトのテスト
docs/repo-patrol.md           repo-patrol の導入と更新の手順
```

## Validation

```bash
pnpm install --frozen-lockfile
pnpm test:hooks
pnpm lint
```

## Operations

- 変更ルール: [CONTRIBUTING.md](CONTRIBUTING.md)
- 変更履歴: [CHANGELOG.md](CHANGELOG.md)
