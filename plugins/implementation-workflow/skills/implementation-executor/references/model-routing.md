# Model Routing

model は task の不確実性と必要な能力で選び、effort は必要な推論の深さで選ぶ。目標は、受入条件を満たしたうえで、実行・再試行・委任・統合を合わせた総コストを抑えること。新しい model や高い effort に揃えても品質は上がらず、費用と待ち時間が増えるだけのことが多い。

下表は vendor の公式推奨に沿った起点で、実測した最適値ではない。確認日は 2026-12-23。判断はこの file と `host-adapters.md` で足りる。

## Selection Order

ユーザーが選んだ main の model と effort、budget、組織の policy は、そのまま使う。main の設定変更や別 session の起動を求めると、ユーザーの判断を上書きすることになるため。

main は通常どおり要件確認・調査・実装を進め、その中で scope、未知点、受入条件を把握する。routing のためだけに調査や benchmark をしない。委任するかは `review-and-parallelism.md` の Delegation Value Test で決め、曖昧さや複数箇所の結合が残る feature は main が実装まで持つ。

委任すると決めた時だけ、下表で worker の model と effort を選ぶ。軽い model に渡せるのは、scope、期待結果、確認方法、親へ戻す条件を短く書ける部分だけ。探索を別 context に隔離することと、model を軽くすることは別の判断として扱う。選んだ値は host の設定面（明示指定、agent definition、継承）で適用する。要求した値と実際に使われた値は違い得るので、結果は diff と acceptance evidence で受理する。

## Task-based Starting Points

ID: GPT-6.3 Astra=`gpt-6.3-astra`、GPT-6.2 Sol=`gpt-6.2-sol`、GPT-6 Luna=`gpt-6-luna`。Claude Opus 5.6=`claude-opus-5-6`、Sonnet 5.6=`claude-sonnet-5-6`、Haiku 5.5=`claude-haiku-5-5`。Claude Code の `opus` / `sonnet` / `haiku` alias の解決先は provider と環境変数で変わる。

| Task / role | Codex | Claude Code | 上げる条件 |
| --- | --- | --- | --- |
| main を新しく選ぶよう求められた | GPT-6.3 Astra（client の既定 effort。Codex の起点は Light = `low`） | Opus 5.6 `medium` | 難しい判断は下の高難度 role へ |
| 既知 command の実行、抽出、明確な read-only 確認 | Luna `high`（定型なら `medium`） | Haiku 5.5 `low`（bundled `verification-worker`）。判断を伴う read-only 作業は `medium` | log の因果関係を追うなら通常 worker |
| 期待 diff と確認方法が明確な機械的編集 | Luna `high` | Sonnet 5.6 `medium`（bundled `implementation-worker`） | 推測が要る変更なら通常 worker |
| scope・期待結果・確認方法が明確な実装 / 探索 / debugging | GPT-6.2 Sol（client の既定 effort） | Sonnet 5.6 `medium`、長い・難しいものは `high` | 複雑な制御フローや edge case は GPT-6.2 Sol `high` / Opus 5.6 `high` |
| 独立した bug-finding / code review | GPT-6.2 Sol `high`（fresh context） | Opus 5.6 `medium`（bundled `adversarial-reviewer`） | 高リスク・深い設計判断は高難度 role |
| architecture、未知の root cause、高リスクの review / 統合 | GPT-6.3 Astra `medium`〜`high` | Opus 5.6 `high` | 測定できる品質差がある時だけ `xhigh` / `max` |

Luna と Haiku には、未知の architecture、security、auth / billing / migration の判断を任せない。小型 model の能力不足は高い effort では補えず、再試行と手戻りが増えるため。

Opus 5.6 と Sonnet 5.6 の既定 effort は `medium` で、同じ effort 名でも前世代とは推論量が違う。Opus 5 の `high` や Sonnet 5.5 の既定 `high` に合わせた設定は持ち込まず、task に合わせて選び直す。Opus 5.6 は 30 日の data retention を要するので、ZDR の組織などで選べない時は Opus 5.5 を使う。

Fable は routing の候補にしない。Fable 5.2 は Opus 5.6 より上位の model だが、ほとんどの作業は Opus 5.6 で足り、単価は 2 倍になる。ユーザーが main に Fable を選んでいる時は、Selection Order のとおりそのまま使う。

Codex で GPT-6.3 Astra が選べない時（rollout 前の plan など）は GPT-6.2 Astra を、GPT-6.2 Sol が選べない時（admin が有効化していない Enterprise / Edu workspace など）は GPT-6.1 Sol を使う。どちらも前世代で、使った model を報告に残す。GPT-5.6 系は Codex から退役したので fallback に使わない。

前世代の model に alias が解決される provider では、その model の既定 effort に従う。Opus 5.5 は `medium`、Sonnet 5.5 は `high` が既定で、Haiku 4.5 は effort に対応しない。

Astra や Opus 5.6 の低 effort も、通常の実装の候補に残す。main がすでに理解している仕事は、軽い model へ説明し直すより、強い model がそのまま終える方が速く安いことがある。コストには cache、出力、再計画、親の再調査、並列起動時の context 複製を含める。API 価格を Codex や Claude Code の plan 使用量に換算しない。

## Effort And Escalation

Codex は client の既定 effort から始める。公式の起点は Astra が Light（CLI の `low`）、Luna が `high`、Sol は client が選んだ値。effort を上げるのは、計画・分析・確認の多い task だけにする。`max` は 1 つの task の推論を深くする設定で、`ultra` は subagents による並列の orchestration を指す。ほとんどの task はどちらも要らない。Luna には `ultra` がなく、GPT-6.3 Astra は Pro mode と Ultrafast に対応しない。

Claude の既定 effort は Opus 5.6、Sonnet 5.6、Haiku 5.5 のいずれも `medium`。agentic coding は、明確な task なら `medium`、難しい task や長い task なら `high` から始める。`xhigh` と `max` は、測定できる品質差がある時だけ使う。

失敗したら、まず原因を分ける。入力が足りないなら context を補い、tool、権限、環境の失敗ならその原因を直す。方針が妥当で推論だけが足りない時に、はじめて effort を上げる。未知の因果関係、scope 外の判断、相反する高リスクの evidence は、main か高難度 role に戻す。

同じ原因に対して、同じ model、effort、prompt で再試行を繰り返さない。結果は変わらず、費用だけが増える。別の worker に割り当て直す時は、試した内容、diff、重要な log、未解決の判断を渡す。`ultra` と `ultracode` は、失敗した worker の「次の effort」としては使わず、独立した workstream がある時だけ検討する。

## Early Return And Outcome Record

worker は、要件や設計の矛盾、想定外の scope 拡大、説明できない失敗、相反する evidence に当たったら、その判断に依存する編集を止めて main に返す。ここで進めると、main が覆す判断の上に作業が積み上がるため。原因と修正が明確な局所エラーは、担当の範囲内で直してよい。

返却には、部分 diff、実行した確認、evidence、未解決の判断を含める。main は同じ仕事を最初からやり直さず、context の補完、直接の実装、設定の調整、別 worker への再割り当てから選ぶ。

委任した作業は、既存の handoff や verification record、または最終報告に短く残す。残すのは task の種類、使った model と effort（確認できなければ `unverified`）、受入結果、差し戻しの有無。新しい ledger や telemetry は作らない。永続的な routing policy や agent definition の変更は提案にとどめ、承認を得てから行う。

## Assignment

委任 prompt には、次を短く含める。

- role、accepted scope、read / write scope、禁止操作（`safety-guardrails.md` の該当分）、必要な context と repo 固有の規約。
- 選んだ model と effort、その理由。host の既定や definition をそのまま使うなら、その旨。
- acceptance criteria、必要な verification、親へ戻す条件、返却形式。

検証は「もう一度自己確認せよ」のような一般的な指示にせず、必要な確認と evidence を具体的に指定する。review には severity、confidence、evidence 付きで findings を返させ、取捨は親が行う。更新され得る仕様を扱う時は、低 effort の worker にも一次資料の確認を明示する。

## Primary Sources

- [Codex models](https://learn.chatgpt.com/docs/models)
- [Codex subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents)
- [GPT-6.3 Astra](https://developers.openai.com/api/docs/models/gpt-6.3-astra.md)
- [OpenAI latest model guide](https://developers.openai.com/api/docs/guides/latest-model)
- [Claude models overview](https://platform.claude.com/docs/en/about-claude/models/overview)
- [Claude effort](https://platform.claude.com/docs/en/build-with-claude/effort)
- [Prompting Claude Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)
- [Prompting Claude Sonnet 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6)
- [Claude prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- [Claude Code subagents](https://code.claude.com/docs/en/sub-agents)
- [When to fold subagents into your main agent loop](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop)
