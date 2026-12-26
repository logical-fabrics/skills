# Contributing

このリポジトリは、Logical Fabrics が各リポジトリへコピーして使う agent skill の正本です。

## 原則

- `.claude/skills/repo-patrol/` は、各リポジトリへコピーして使う skill の正本。クラウドのセッションが plugin を読まないため、plugin ではなくコピーで配る。変更したら `pnpm test:hooks` を通し、コピー先は `docs/repo-patrol.md` の手順で更新する。巡回の事例を書くときは、`AGENTS.md` の public repo の規則に従う。
- スキル本文は日本語を既定にする。
- `SKILL.md` の frontmatter デリミタ `---` は必ずファイル 1 行目に置く。先頭に HTML コメント等を置くと frontmatter バリデーションが壊れる。
- 過剰設計を避ける。host の組み込み機能（plan mode、`/code-review`、`/goal`、hooks など）で足りることを skill にしない。
- この repo の運用で再利用すべきルールは memory ではなく、`AGENTS.md`、`CONTRIBUTING.md`、`docs/` に残す。

## スキル本文の書き方

対象は Claude Opus 5.6 / Sonnet 5.6 / Haiku 5.5 の世代。書き方の根拠は Anthropic の [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) と [Prompting Claude Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)。

skill は、能力は高いが repo の事情を知らない同僚に渡す依頼文として書く。何を達成したいか、守る制約、終わったと判断する方法を書き、指示には理由を添える。現行 model は指示を文字どおりに強く守るので、理由のない規則は想定外の場面にまで当てはめられる。理由があれば、model はその意図から場面ごとに判断できる。

判断を伴う振る舞いは、条件と理由がつながる短い段落の平叙文で書く。箇条書きは、互いに独立した項目の列挙、参照データ、表に使う。箇条書きにすると規則と理由が切り離され、優先順位も見えなくなるため。番号付きの手順は、順番が結果を変える時だけにする。手順を細かく決めすぎると、model が自分で立てる計画より悪い結果になりやすい。

強調は普通の声量で書く。`CRITICAL` / `MUST` / 太字の多用 / 「必ず」の連発は、過剰な発火と、必要のない慎重さを招く。逆に、要件に「できれば」「なるべく」を付けると、やらなくてよい許可として読まれる。

望む振る舞いを肯定文で書く。禁止は、安全、不可逆な操作、配布物の契約のような実在する制約に限り、対象の操作と理由を名指しする。「〜しない」を並べると、model がしないはずだった失敗に注意を引き寄せることがある。

推論の深さを文章で操作しない。「よく考えて」「step by step」「もう一度自己確認して」は書かず、推論量は effort で調整する。検証は、走らせる check と求める evidence を具体的に書く。

host がすでに持つ振る舞い（進捗報告の頻度、最後まで自律的に進めること、独立した tool call の並列化、一般的な委任判断）を skill で定義し直さない。Opus 5.6 / Sonnet 5.6 の prompting page にある prompt 例は API を直接呼ぶ application 向けで、page 自身が Claude Code には不要としている。skill に書くのは、その skill 固有の手順、成果物の契約、品質基準、安全上の制約だけ。

model の出力に、範囲のない文体規則を課さない。「簡潔に」「1 文で」「文法を省いて短く」のような規則は、返答、進捗報告、生成する docs のすべてに効き、Opus 5.6 では読みにくい文章になる。出力の形が重要なら、誰が読み、何を必要としているかを書く。特定の成果物の形式（Slack に投稿する結果の section など）を決めるのは構わない。

skill 本文も、自然な完全文で書く。1 文の長さや 1 文あたりの指示数に厳しい上限を設けると、文が途切れがちになり、理由も書けなくなる。

同じ規則は 1 箇所にだけ書き、他の file からは参照する。言い回しの違う重複があると、model はどちらが正しいかを調停するのに effort を使う。規則は今の形だけを書き、経緯、incident、「以前は」「もう〜しない」のような差分の言い方は入れない。経緯は `CHANGELOG.md` に残す。

## 変更後チェック

```bash
pnpm test:hooks
pnpm lint
```
