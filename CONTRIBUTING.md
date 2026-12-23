# Contributing

このリポジトリは、Logical Fabrics のエンジニアへ配布する agent skills / plugins の正本です。

## 原則

- 既存 plugin の skill body を直接重複させない。
- Codex 固有情報は `.codex-plugin/`、Claude Code 固有情報は `.claude-plugin/` に閉じ込める。
- host の plugin schema が root-level component directory を要求する場合は公式配置を優先し、その component が host 固有であることを docs と host adapter に明記する。現在の `agents/` は Claude Code plugin subagents として扱う。
- manifest のメタ表現は host スキーマに合わせる（意図的な host 固有差分）。Codex は marketplace 提示用の `interface` ブロックを使う。Claude Code には `interface` 概念がないため、提示メタは top-level の `displayName` / `keywords` で表し、`interface` は入れない。Claude は未知フィールドを無視するが `claude plugin validate --strict` が警告にするため。`version` は両 manifest で常に同値。
- 共通ルールは `skills/<skill>/references/` に分割する。
- スキル本文は日本語を既定にする。
- `SKILL.md` の frontmatter デリミタ `---` は必ずファイル 1 行目に置く。先頭に HTML コメント等を置くと frontmatter バリデーションが壊れる。
- 社員が使い続けても成果物が散らからないよう、artifact lifecycle を壊さない。
- 過剰設計を避ける。新しい仕組みを足す前に、既存の references / scripts / docs で足りるか確認する。
- `.claude/skills/repo-patrol/` は plugin ではなく、各リポジトリへコピーして使う skill の正本。クラウドのセッションが plugin を読まないため。変更したら `pnpm test:hooks` を通し、コピー先は `docs/repo-patrol.md` の手順で更新する。巡回の事例を書くときは、`AGENTS.md` の public repo の規則に従う。
- この repo の運用で再利用すべきルールは memory ではなく、`AGENTS.md`、`CLAUDE.md`、`CONTRIBUTING.md`、`docs/` に残す。
- Claude Code では薄い slash command alias を増やさず、skill の自然文 trigger と description を優先する。独立した手動 workflow がある場合だけ command を追加する。
- 配布済み plugin の manifest、skills、references、description、component inventory、host exposure を変えたら、`.codex-plugin/plugin.json` と `.claude-plugin/plugin.json` の version を同じ値に bump する。
- version を変えないと、Claude Code などの installed plugin が既存 version を最新と判断し、更新内容を再取得しないことがある。

## スキル本文の書き方

対象は Claude Opus 5.6 / Sonnet 5.6 / Haiku 5.5 と GPT-6.3 Astra / GPT-6.2 Sol / GPT-6 Luna の世代。書き方の根拠は Anthropic の [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) と [Prompting Claude Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)、model と委任の根拠は `docs/model-routing-research.md`。

skill は、能力は高いが repo の事情を知らない同僚に渡す依頼文として書く。何を達成したいか、守る制約、終わったと判断する方法を書き、指示には理由を添える。現行 model は指示を文字どおりに強く守るので、理由のない規則は想定外の場面にまで当てはめられる。理由があれば、model はその意図から場面ごとに判断できる。

判断を伴う振る舞いは、条件と理由がつながる短い段落の平叙文で書く。箇条書きは、互いに独立した項目の列挙、参照データ、表に使う。箇条書きにすると規則と理由が切り離され、優先順位も見えなくなるため。番号付きの手順は、順番が結果を変える時だけにする。手順を細かく決めすぎると、model が自分で立てる計画より悪い結果になりやすい。

強調は普通の声量で書く。`CRITICAL` / `MUST` / 太字の多用 / 「必ず」の連発は、過剰な発火と、必要のない慎重さを招く。逆に、要件に「できれば」「なるべく」を付けると、やらなくてよい許可として読まれる。

望む振る舞いを肯定文で書く。禁止は、安全、不可逆な操作、配布物の契約のような実在する制約に限り、対象の操作と理由を名指しする。「〜しない」を並べると、model がしないはずだった失敗に注意を引き寄せることがある。

推論の深さを文章で操作しない。「よく考えて」「step by step」「もう一度自己確認して」は書かず、推論量は effort で調整する。検証は、走らせる check と求める evidence を具体的に書く。

host がすでに持つ振る舞い（進捗報告の頻度、最後まで自律的に進めること、独立した tool call の並列化、一般的な委任判断）を skill で定義し直さない。Opus 5.6 / Sonnet 5.6 の prompting page にある prompt 例は API を直接呼ぶ application 向けで、page 自身が Claude Code には不要としている。skill に書くのは、plugin 固有の lane 境界、成果物の契約、品質基準、安全上の制約だけ。

model の出力に、範囲のない文体規則を課さない。「簡潔に」「1 文で」「文法を省いて短く」のような規則は、返答、進捗報告、生成する docs のすべてに効き、Opus 5.6 では読みにくい文章になる。出力の形が重要なら、誰が読み、何を必要としているかを書く。特定の成果物の形式（audit report の section など）を決めるのは構わない。

skill 本文も、自然な完全文で書く。1 文の長さや 1 文あたりの指示数に厳しい上限を設けると、文が途切れがちになり、理由も書けなくなる。

同じ規則は 1 箇所にだけ書き、他の file からは参照する。言い回しの違う重複があると、model はどちらが正しいかを調停するのに effort を使う。規則は今の形だけを書き、経緯、incident、「以前は」「もう〜しない」のような差分の言い方は入れない。経緯は `CHANGELOG.md` に残す。

coding は main 1 体で通すことを既定にし、工程（実装 / test / 確認）で agent を分ける指示や、自分の作業を subagent に再確認させる指示を書かない。委任の既定は host で違う。Claude Code は指示がなくても subagent を起動するので、skill には起動を抑える条件を書く。Codex は skill や `AGENTS.md` の指示で起動するので、許可する条件を書く。どちらも `implementation-executor/references/review-and-parallelism.md` を正本にする。

model 名、effort、host の設定仕様は `model-routing.md` と `host-adapters.md` に集め、他の file からは参照だけにする。host の version 番号や環境変数は、判断に必要なものだけを書く。

## 変更前チェック

1. 変更対象 skill の `SKILL.md` を読む。
2. 関連する `references/` を読む。
3. Codex / Claude Code のどちらか片方だけに効く変更か、共通変更かを分ける。
4. 社員配布時に壊れる導入手順がないか確認する。
5. 配布済み plugin に影響する変更なら、version bump が必要か確認する。

## 変更後チェック

```bash
pnpm validate
pnpm lint
```

plugin discovery や command 動作に関わる変更では、[docs/release-process.md](docs/release-process.md) の smoke test も行う。
