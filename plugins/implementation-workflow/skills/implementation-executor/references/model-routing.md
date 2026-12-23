# Model Routing

model は task の不確実性と必要な能力で、effort は必要な推論の深さで選ぶ。目標は受入条件を満たしたうえで総コスト（実行・再試行・委任・統合）を抑えること。新しい model や高い effort に揃えることは目的にしない。

下表は vendor 公式推奨に沿った起点で、実測の最適値ではない。確認日は Claude が 2026-12-23、Codex が 2026-10-26。判断はこの file と `host-adapters.md` で足りる。

## Selection Order

1. ユーザーが選んだ main の model / effort、budget、組織 policy をそのまま使う。main の設定変更や別 session の起動を求めない。
2. main は通常どおり要件確認・調査・実装を進め、その中で scope、未知点、受入条件を把握する。routing のためだけの調査や benchmark はしない。
3. 委任するかは `review-and-parallelism.md` の Delegation Value Test で決める。曖昧さや複数箇所の結合が残る feature は main が実装まで持つ。
4. 委任する時だけ下表で worker の pair を選ぶ。軽い model に渡すのは、scope、期待結果、確認方法、親へ戻す条件を短く書ける部分だけ。探索の隔離と model の軽量化は別に判断する。
5. host の設定面（明示指定、agent definition、継承）で適用する。要求値と実効値は違い得るので、結果は diff と acceptance evidence で受理する。

## Task-based Starting Points

ID: GPT-6 Astra=`gpt-6-astra`、GPT-6.1 Sol=`gpt-6.1-sol`、GPT-6 Luna=`gpt-6-luna`。Claude Opus 5.6=`claude-opus-5-6`、Sonnet 5.6=`claude-sonnet-5-6`、Haiku 5.5=`claude-haiku-5-5`、Fable 5.2=`claude-fable-5-2`。Claude Code の `opus` / `sonnet` / `haiku` / `fable` alias の解決先は provider と環境変数で変わる。

| Task / role | Codex | Claude Code | 上げる条件 |
| --- | --- | --- | --- |
| main を新しく選ぶよう求められた | GPT-6.1 Sol（client の既定 effort）。最難関の end-to-end 作業は Astra `low` | Opus 5.6 `medium`。長時間・最難関の一連作業は Fable 5.2 `high` | 難しい判断は下の高難度 role へ |
| 既知 command の実行、抽出、明確な read-only 確認 | Luna `high`（定型なら `medium`） | Haiku 5.5 `low`（bundled `verification-worker`）。判断を伴う read-only 作業は `medium` | log の因果関係を追うなら通常 worker |
| 期待 diff と確認方法が明確な機械的編集 | Luna `high` | Sonnet 5.6 `medium`（bundled `implementation-worker`） | 推測が要る変更なら通常 worker |
| scope・期待結果・確認方法が明確な実装 / 探索 / debugging | GPT-6.1 Sol `medium` | Sonnet 5.6 `medium`、長い・難しいものは `high` | 複雑な制御フローや edge case は GPT-6.1 Sol `high` / Opus 5.6 `high` |
| 独立した bug-finding / code review | GPT-6.1 Sol `high`（fresh context） | Opus 5.6 `medium`（bundled `adversarial-reviewer`） | 高リスク・深い設計判断は高難度 role |
| architecture、未知の root cause、高リスクの review / 統合 | Astra `medium`〜`high` | Opus 5.6 `high`、最難関は Fable 5.2 `high` | 測定できる品質差がある時だけ `xhigh` / `max` |

- Luna / Haiku に未知の architecture、security、auth / billing / migration の判断を任せない。小型 model の能力不足を高い effort で補おうとしない。
- Opus 5.6 と Sonnet 5.6 は `medium` が既定。Opus 5 の `high` や Sonnet 5.5 の既定 `high` に合わせた設定を持ち込まない。
- Opus 5.6 と Fable 5.2 は 30 日の data retention を要する。ZDR の組織などで選べない時は Opus 5.5 を使う。
- GPT-6.1 Sol が選択できない環境（rollout 前の plan、admin が有効化していない Enterprise / Edu workspace など）では前世代の GPT-6 Sol を使う。GPT-6 系もなければ GPT-5.6 系を使う: Astra / 複雑な Sol の作業 → GPT-5.6 Sol、通常の Sol の作業 → GPT-5.6 Terra、Luna → GPT-5.6 Luna。
- Opus 5.5 / Sonnet 5.5 / Fable 5.1 / Haiku 4.5 は前世代。alias がそれらに解決される provider では、Opus 5.5 は `medium`、Sonnet 5.5 と Fable 5.1 は `high` が既定で、Haiku 4.5 は effort 非対応。
- Fable 5.2 や Astra の低 effort も通常実装の候補に残す。理解済みの仕事は、軽い model へ再説明するより強い model がそのまま終える方が速く安い場合がある。
- コストには cache、出力、再計画、親の再調査、並列起動時の context 複製を含める。API 価格を Codex / Claude Code の plan 使用量に換算しない。

## Effort And Escalation

- Codex は client の既定 effort から始める。公式の起点は Luna `high`、Astra `low`、GPT-6.1 Sol は API 既定 `medium`。上げるのは計画・分析・確認が多い task だけ。`max` は単独推論を深くする設定、`ultra` は subagents による並列 orchestration で、Luna には `ultra` がない。ほとんどの task はどちらも不要。
- Claude の既定は Opus 5.6 / Sonnet 5.6 / Haiku 5.5 が `medium`、Fable 5.2 が `high`。agentic coding は、明確な task は `medium`、難しい・長い task は `high` から始める。`xhigh` / `max` は測定できる品質差がある時だけ。同じ effort 名でも model 間で推論量は違う。
- 失敗したら原因を分ける。入力不足なら context を補い、tool / 権限 / 環境の失敗はその原因を直す。方針が妥当で推論が足りない時だけ effort を上げる。未知の因果関係、scope 外判断、相反する高リスク evidence は main か高難度 role に戻す。
- 同じ原因に同じ model / effort / prompt で再試行を繰り返さない。再割当時は試行内容、diff、重要 log、未解決判断を渡す。
- `ultra` / `ultracode` を失敗した worker の「次の effort」として使わない。独立 workstream がある時だけ検討する。

## Early Return And Outcome Record

- worker は要件 / 設計の矛盾、想定外の scope 拡大、説明できない失敗、相反する evidence に当たったら、その判断に依存する編集を止めて main に返す。原因と修正が明確な局所エラーは担当内で直してよい。
- 返却には部分 diff、実行した確認、evidence、未解決判断を含める。main は同じ仕事を最初からやり直さず、context 補完、直接実装、設定調整、別 worker への再割当から選ぶ。
- 委任した作業は、既存の handoff / verification record か最終報告に、task の種類、使った pair（確認できなければ `unverified`）、受入結果、差し戻しの有無を短く残す。新しい ledger や telemetry は作らない。永続的な routing policy や agent definition の変更は提案にとどめ、承認後に行う。

## Assignment

委任 prompt には次を短く含める:

- role、accepted scope、read / write scope、禁止操作（`safety-guardrails.md` の該当分）、必要な context と repo 固有の規約。
- 選んだ model / effort と理由（host の既定や definition をそのまま使うならその旨）。
- acceptance criteria、必要な verification、親へ戻す条件、返却形式。

「もう一度自己確認せよ」のような一般的な指示は書かず、必要な検証と evidence を具体的に指定する。review には severity、confidence、evidence 付きで findings を返させ、取捨は親が行う。更新され得る仕様は、低 effort の worker にも一次資料の確認を明示する。

## Primary Sources

- [Codex models](https://learn.chatgpt.com/docs/models)
- [Codex subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents)
- [OpenAI latest model guide](https://developers.openai.com/api/docs/guides/latest-model)
- [Claude models overview](https://platform.claude.com/docs/en/about-claude/models/overview)
- [Claude effort](https://platform.claude.com/docs/en/build-with-claude/effort)
- [Prompting Claude Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)
- [Prompting Claude Sonnet 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6)
- [Prompting Claude Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)
- [Claude prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- [Claude Code subagents](https://code.claude.com/docs/en/sub-agents)
- [When to fold subagents into your main agent loop](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop)
