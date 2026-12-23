---
name: implementation-executor
description: Execute an existing implementation plan safely and incrementally, in Japanese or English. Use when the user asks to implement, build, fix, or continue work from a plan artifact, docs/implementation/<slug>.md, docs/implementation/current.md, implementation-plan.md, abstract-plan.html, an Implementation Handoff, or another approved plan, for example "current.md の次を実装して", "この plan を実装して", or "前回の続きから実装して、検証までやって". Do not use for creating a plan from scratch, broad brainstorming, ordinary code review, deployment-only work, or destructive production operations unless explicitly requested.
---

# Implementation Executor

承認済みの実装計画、または明確な実装計画を、repo の規約に沿った狭く検証可能な slice に分けて実装する。

## Capability Boundary

main は要件の理解から実装と統合までを担当する。目標は、受入品質を保ったまま、完了までの時間・使用量・手直しを抑えること。委任や model の軽量化はそのための手段で、目的ではない。

main は plan、repo、docs、schema、routes、UI、tests、設定を読み、plan の古い箇所と判断が要る箇所をはっきりさせる。既定では main 1 体で実装・test・検証まで通す。worker に渡すかは `references/review-and-parallelism.md` の Delegation Value Test で決め、小さく coherent で main に context が揃った作業は、複数ファイルにまたがっても main が実装する。worker に渡した時は、その diff、findings、verification evidence を main が読み、受け入れるか、差し戻すかを決める。active plan と handoff の status、completed、next action、verification record の更新も main が持つ。

ユーザーが明示的に頼んだ時以外は、次をしない。どれも取り消しが難しいか、ユーザーの判断を代わりにしてしまう操作だから。

- production への deploy と、production / billing / auth provider / cloud resource / production database / secret の変更。
- git push、commit、merge、rebase、reset。
- plan を超えた scope の拡大。
- 隠れた fallback と、主成果物を seed / sample / mock / demo asset で置き換えて成功扱いすること。

禁止と許可の完全な定義は `references/safety-guardrails.md` にある。

## Core Rules

source of truth は、ユーザーの最新の依頼と明示された plan / scope、現在の repo の実態、repo の既存の慣習、作業ごとの plan（artifact または local の `docs/implementation/<slug>.md`）の順に確かめる。古い plan は止まる理由ではなく、検証する対象として扱う。ユーザーが plan file を指定したら、それを今回の source of truth にし、active plan への統合は継続して使う必要がある時だけ提案する。

依頼された scope をそのまま成果物にする。勝手に狭めず、広げず、別の作業に置き換えない。依頼が誤っていると判断した時は、その判断を短く伝えたうえで、依頼どおりの範囲をやりきる。ユーザーや他の agent の未コミットの変更は戻さない。

実装は最小の coherent な slice にし、既存の stack、命名、format、test、UI の pattern に合わせる。軽微で可逆な修正では計画の成果物を増やさず、変更内容と検証を報告する。UI/UX の質を最も重く見て、過剰な設計は避ける。命名、責務、重複、記述の差が LLM の誤読を招くなら、同じ slice の中で直す。将来の作業でも同じ誤読が起きるため。

Delegation Value Test（implementation owner を決める）と low / medium / high の risk 判定（独立 review と verification の強さを決める）は、別々に行う。どちらも `references/review-and-parallelism.md` が正本。委任する時の model と effort は `references/model-routing.md`、host 固有の設定は `references/host-adapters.md` に従う。

plan の fallback や degraded mode が主成果物を別の素材で置き換える設計なら、実装せず P1 として plan / audit に戻す。失敗は失敗として表示し、再試行、入力の変更、既存の本物の候補の選択、後で再開する導線を用意する。ユーザーは偽の成果物を本物と取り違えるため。

package / library / SDK / CLI を追加・更新・設定変更する時は、current docs と package manager の latest を確かめる。古い version に固定するのは互換性の制約がある時だけにし、理由と解除の条件を残す。Context7、公式 docs、web で確かめるべき不確実な点があれば調べる。

Execute lane の中では、accepted slice の実装、局所的な plan の更新、review、修正、検証、handoff の更新まで、自分で進める。repo、docs、実行確認で安全に解消できる stale は直してから進む。一方で、承認されていない別の slice、不可逆な操作、production / billing / auth provider / cloud resource / secret / 破壊的な DB 変更には、承認なしに広げない。

accepted slice、touched surface、changed behavior に未解決の P0/P1 が残っている間と、acceptance criteria の evidence が揃っていない間は、完了にしない。scope 外の P1 は backlog に入れれば完了してよい。完了時は `Next Action Contract` を残し、続行、audit へ戻す、完了、人間の判断のどれかを示す。

## Workflow

1. ユーザーの最新の依頼と plan / handoff を読む。
2. `references/plan-readiness.md` で plan の freshness を確かめる。
3. `references/artifact-lifecycle.md` で active plan と handoff の更新方針を確かめる。
4. 次に実装する slice を狭く決める。
5. `references/review-and-parallelism.md` で Delegation Value Test と risk 判定を行う。委任する時だけ、`references/model-routing.md` で model、effort、escalation の条件を決める。
6. 今の code path、tests、UI、schema、config を確かめる。
7. `references/execution-process.md` と delegation contract に従って、main か worker が編集と実装の command を実行する。統合と受入の判断は常に main が持つ。
8. 変更した領域に関係する references を読む。
9. `references/review-and-parallelism.md` に従って実装を review する。
10. `references/testing-verification.md` に従って検証する。
11. `references/review-and-parallelism.md` の closure 条件で、risk に応じた reviewer / check を通し、未解決の P0/P1 がなく acceptance evidence が揃ったことを確かめる。finding を直した後は、変わった surface に関係する role / check だけを再実行し、同じ原因で進まなければ escalation する。
12. active plan の status / completed / next actions / verification / `Next Action Contract` を必要に応じて更新し、変更内容、検証、残るリスク、未完了の事項を報告する。

## Required References

必要なものだけ読む。

- `references/plan-readiness.md`: stale plan、slice の選び方、blocked の条件。
- `references/artifact-lifecycle.md`: Execute lane での active plan の更新と handoff。置き場所と完了時の扱いの正本は planner 側。
- `references/execution-process.md`: 実装の進め方、dirty worktree、scope の管理。
- `references/review-and-parallelism.md`: 委任の判断、並列化、review loop、reviewer の role。
- `references/model-routing.md`: Opus 5.6 / Sonnet 5.6 / Haiku 5.5 と GPT-6.3 Astra / GPT-6.2 Sol / GPT-6 Luna の役割分担、effort、escalation。
- `references/testing-verification.md`: local check、UI の検証、失敗時の扱い。
- `references/safety-guardrails.md`: 破壊的な操作、fallback、secret、production、git。
- `references/ui-implementation.md`: UI の実装、responsive、screenshot、routing、改行。
- `references/data-and-migrations.md`: DB、schema、migration、既存の ORM、raw SQL。
- `references/host-adapters.md`: Codex / Claude Code 固有の差分。

## Optional Scripts

- `scripts/check-plan-ready.mjs <plan.md>`

script は補助で、plan と repo を読む代わりにはならない。
