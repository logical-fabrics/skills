# Host Adapters

この file は host 固有の仕組みの違いだけを扱う。model と effort の選び方は `model-routing.md`、委任の判断は `review-and-parallelism.md` が正本。

## Codex / Claude Code 共通

`SKILL.md` と `references/` を正本として読み、host 固有の tool 名は必要な場合だけ使う。

長時間・複数 slice・検証ループを前提にする実行では `/goal` を使う。goal には目的、成功条件、制約、検証条件だけを書き、詳細は active plan に置く。計画が未確定の時、軽微な修正、通常の audit、ユーザー判断待ちでは使わない。goal が実態とずれて残り、終わった作業を続けさせることになるため。

ユーザーの明示指示は skill の指示より優先する。skill の指示を理由に止まる、確認を求める、作業を残す時は、理由になった file と指示を示す。ユーザーがそれを見て、続けるかどうかを決められるようにするため。

## Codex

manifest は `.codex-plugin/plugin.json`。app browser、MCP、Sites などは Codex 固有として扱う。

Codex は `ultra` 以外では、ユーザー、`AGENTS.md`、skill が求めた時に subagent を起動する。この skill が委任を許すのは Delegation Value Test を通った作業だけで、risk 表が求める独立 review はこの test と関係なく起動してよい。`ultra` では host が自分で subagents を使うので、同じ workstream に manual fan-out を足さない。

subagent workflow は既定で有効（`agents.enabled`）。同時数の上限（`agents.max_concurrent_threads_per_session`。`agents.max_threads` は旧名）と、`[agents]` の `default_subagent_model` / `default_subagent_reasoning_effort` はユーザーが設定するもので、plugin 側では変えない。

custom agent は `.codex/agents/` または `~/.codex/agents/` の TOML に書き、`model` と `model_reasoning_effort` を持てる。各項目は、spawn 時の指定、`[agents]` の default、親の値の順に解決され、custom agent file の明示値がその後に優先する。file が `model` だけを指定すると、それまでに解決された effort が残り、新しい model が対応しない値になり得る。必要な effort は file にも書く。

spawn tool の field 名と fork の制約は、現在の tool schema を正とする。full-history fork に model や effort の override を渡せない時に別の pair が必要なら、fork せず、必要な context を assignment にコピーする。

subagents は親の sandbox と approval の設定を継承し、custom agent file では `sandbox_mode`、`approval_policy`、`model_provider`、`mcp_servers` を上書きできない。編集しないよう指示しても read-only の sandbox にはならないので、read-only の役割は指示と返却内容の確認で守る。承認を表示できない非対話実行では、承認が要る操作は失敗し得る。model を変えて権限不足を回避しない。

選択できない model ID は要求しない。GPT-6.3 Astra や GPT-6.2 Sol が使えない環境では `model-routing.md` の fallback を使い、差異を報告する。

## Claude Code

manifest は `.claude-plugin/plugin.json`。plugin skill は namespace 付きで扱う。thin slash command alias は配布せず、skill の自然文 trigger と description を入口にする。

Opus 5.6 などの現行 model は、指示がなくても subagent を起動する。この plugin は委任を促す指示を足さず、Delegation Value Test で「main が直接やる」に当たる作業では起動しない。

`plugins/implementation-workflow/agents/` の bundled agents は Claude Code 専用で、いずれも Agent tool を持たない leaf として動く。

- `implementation-worker`: `sonnet` / `medium`。長い diagnostic や難しい diagnostic は invocation で `high` にする。
- `adversarial-reviewer`: `opus` / `medium`。
- `verification-worker`: `haiku` / `low`。

plugin の agent では `hooks`、`mcpServers`、`permissionMode` が無視されるので、bundled agents の権限は `tools` で絞る。

fork（`subagent_type: "fork"`、skill の `context: fork`）は親の会話と model を引き継ぎ、fork mode は既定で有効。探索の続きには向くが、独立 review には使わない。実装者の会話を引き継ぐと、同じ前提で同じ見落としをするため。

model は、invocation の `model`、agent definition、`CLAUDE_CODE_SUBAGENT_MODEL`、main の順に解決される。`CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` の時は前の 2 つが無視される。`opus` のような family alias は、main が同じ family なら main と同じ version で動く。fork でない subagent は invocation の `effort` で definition の `effort` を上書きでき、`CLAUDE_CODE_EFFORT_LEVEL` はその両方より優先する。definition の既定で足りる時は effort を渡さない。組織の上限で実効値が変わり得るので、確認できない値は `unverified`（要求したが実効値を確認できない）とする。

入れ子の深さと同時数の上限（`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` / `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`）はユーザーが設定するもので、plugin 側では変えない。bundled agents は leaf なので入れ子を作らない。

Workflow tool（`ultracode` を含む）は、ユーザーが multi-agent orchestration を明示した時だけ使い、使っている workstream には manual fan-out を重ねない。

Claude が起動する subagent は既定で background で動き、結果は後の turn に届く。AskUserQuestion はどの subagent も使えないので、ユーザー判断が要る作業は main で扱う。

必要な pair の agent がない時は、既存の適切な read-only agent か継承した設定を使う。それもできなければ `selection-unavailable`（必要な pair を設定できない）として返す。高 effort の review のために書き込み可能な worker を流用しない。review の権限の境界が崩れるため。

## API harness を移行する場合だけ

この plugin は API client を実装しない。独自 harness を移行する時は、通常の tool 呼び出しに API parameter を持ち込まず、各 vendor の migration guide を確認する。

- Opus 5.6 / Sonnet 5.6: `thinking: {"type": "disabled"}`（Sonnet 5.6 は `between_tools` も）、`budget_tokens`、forced `tool_choice`（`any` / `tool`）、sampling parameter、prefill は 400 になる。推論量は effort で調整し、既定の `medium` に頼らず明示する。structured outputs は `stop_reason: "schema_enforcement_failed"` で止まり得る。Opus 5.6 は 30 日の data retention を要する。
- GPT-6.3 Astra: GPT-6.2 Astra からは model ID の差し替えで移り、tool と reasoning effort はそのまま使える。effort は `low` から `max` で、Pro mode と `ultrafast` の service tier には対応しない。

確認日: 2026-12-23。根拠: [Codex subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents)、[Codex models](https://learn.chatgpt.com/docs/models)、[GPT-6.3 Astra](https://developers.openai.com/api/docs/models/gpt-6.3-astra.md)、[OpenAI latest model guide](https://developers.openai.com/api/docs/guides/latest-model)、[Claude Code subagents](https://code.claude.com/docs/en/sub-agents)、[Opus 5.6 migration](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide)。
