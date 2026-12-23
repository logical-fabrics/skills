# Source of Truth

情報が食い違った時は、次の順に優先する。上ほど、ユーザーの今の意図と repo の今の状態に近いため。

1. ユーザーの最新の依頼。
2. ユーザーが明示した plan file、scope、attached artifact。明示された plan も、今の repo の実態と照らして使う。
3. 今の repo、docs、schema、tests、UI、config。
4. 既存の repo の計画置き場、active plan、運用の慣習。
5. 作業ごとの plan（Claude Code では artifact、それ以外では local の `docs/implementation/<slug>.md`）。repo に慣習がない時の既定の anchor で、2〜4 を上書きしない。
6. 今の公式 docs、Context7、一次情報。
7. live system。必要な時だけ。
8. 過去の plan、memory、historical notes。検証する対象として扱う。

古い plan、古い docs、既存の skill の文言は source of truth ではない。今の repo とユーザーの最新の意図に照らしてから使う。
