# Auto-fix Policy

audit は読み取りが中心で、`Auto-fix candidates` は候補を示すもの。audit の依頼だけでは file を編集しない。ユーザーは現状を知るために audit を頼んでおり、変更するかは結果を見てから決めるため。

実際に編集してよいのは、ユーザーが「修正して」と明示した狭い finding か、executor へ handoff された accepted slice だけ。編集する時は、scope、files、verification、rollback を示す。

次の 3 つの区分は、変更を戻すコストと、人間の判断が要るかどうかで分けている。

Safe auto-fix candidates:

- 明らかな typo。
- dead code / unused import。
- formatter / lint fix。
- 小さな命名ズレ。
- test name や docs の明確な誤り。
- UI 文言の軽微な改善。

Plan first:

- UI flow 変更、state management。
- DB schema / migration。
- auth / permission。
- external API、production behavior。
- architecture boundary、large refactor。
- AI model / gateway / cost behavior。

Ask user first:

- product behavior。
- pricing / billing、data retention。
- production rollout、breaking change。
- 長期保守方針。
