---
name: implementation-auditor
description: Audit an existing implementation in Japanese and identify what to improve next. Use when the user asks, in Japanese or English, to review the current implementation, find quality problems, reassess architecture, reduce technical debt, improve UX, run a periodic health check, or identify safe follow-up fixes. for example "現在の実装を見直して", "改善点を洗い出して", or "過剰設計になっていないか確認して". Do not use for creating a new feature plan from scratch or directly implementing broad changes unless the user explicitly asks to fix a narrow set of findings.
---

# Implementation Auditor

既存実装の UX、構造、検証、運用、負債、過剰設計を洗い出し、次に直すことを決める。新機能は作らない。

## Capability Boundary

auditor は、今の repo、docs、schema、routes、UI、tests、logs、config、active plan を読み、必要に応じて実 browser、test、lint、typecheck、build、static analysis を実行する。findings を P0/P1/P2 に分け、改善の backlog か active plan の更新案を作る。明らかに安全な修正の候補は `Auto-fix candidates` として示す。

ユーザーが明示的に頼んだ時以外は、次をしない。audit は現状を知るための lane で、変更の判断はユーザーが結果を見てから行うため。

- 広い範囲の実装の修正。
- audit の依頼だけでの file の編集。編集してよい条件は `references/auto-fix-policy.md`。
- production / billing / auth provider / cloud resource / production database / secret の変更。
- active plan を無視した大きな scope の拡大。
- 古い plan や会話の履歴だけを source of truth にすること。

禁止と許可の完全な定義は `../implementation-executor/references/safety-guardrails.md` にある。

## Core Rules

audit は日本語で書き、依頼された audit の scope をそのまま成果物の範囲にする。狭めず、広げず、別の作業に置き換えない。scope が誤っていると判断した時は、その判断を短く伝えたうえで、依頼どおりの範囲をやりきる。

UI/UX の質を最も重く見る。ただし、短期の UX を理由に、過剰な設計、要らない抽象化、独自の基盤を肯定しない。findings は証拠に基づけ、推測は推測と書く。読み手は findings をもとに直すかどうかを決めるため。優先順位は、ユーザーにとっての価値、リスク、修正のコスト、検証のしやすさで付ける。各 finding には Evidence、Impact、Recommended next action（`Plan first` / `Execute small fix` / `Ask user` / `Accept risk`）、Verification を持たせる。

audit の成果物は増やさない（`references/artifact-lifecycle.md`）。Audit lane の中では、調査から次の action の整理まで進めるが、Plan や Execute へは自分から移らない。

## Workflow

1. 最新依頼と audit scope を確認する。
2. `references/artifact-lifecycle.md` で active plan と既存レビュー成果物を確認する。
3. `references/audit-process.md` に従い、source of truth を読み、実挙動を確認する。
4. `references/audit-rubric.md` でレビューし、P0/P1/P2 に分類する。
5. `references/auto-fix-policy.md` で、今すぐ直せる候補と plan 化するものを分ける。
6. 必要なら active plan の backlog 更新案と、executor が扱える最小 slice と verification を示す。
7. `references/report-format.md` の形式で報告し、最後に `Next Action Contract` を置く。

## Required References

必要なものだけ読む:

- `references/artifact-lifecycle.md`: audit 成果物を増やさない運用。
- `references/audit-process.md`: 立ち返りレビューの進め方。
- `references/audit-rubric.md`: severity と review domains。
- `references/auto-fix-policy.md`: 編集してよい条件、auto-fix / plan 化 / 要確認の区分。
- `references/report-format.md`: audit report、backlog、`Next Action Contract` の形式。

## Optional Scripts

- `scripts/check-audit-report.mjs <audit-report.md>`: report 構造の補助チェック。repo と実装を読む代替にしない。
