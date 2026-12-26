# エージェント向け指示

このリポジトリは、Logical Fabrics が各リポジトリへコピーして使う agent skill の正本です。今は `.claude/skills/repo-patrol/` だけを置いています。

- skill の挙動を変える前に `CONTRIBUTING.md` を読む。
- この repo の運用ルールは外部 memory に頼らず、この repo 内に残す。
- 長時間・複数 slice・検証ループを前提にする実行作業では、Codex / Claude Code の `/goal` を使う。Goal は短く、目的・成功条件・制約・検証条件に絞る。
- この repo は public。ファイルだけでなく、コミットメッセージ、PR・Issue の本文とコメントにも、非公開リポジトリの名前と PR 番号、取引先名、Slack の ID、他リポジトリの脆弱性の状況（パッケージの版・advisory ID）、ディレクトリ構成やリポジトリ設定を書かない。他リポジトリでの事例は「導入先 A」のように伏せ、版や ID は一般化して書く。
