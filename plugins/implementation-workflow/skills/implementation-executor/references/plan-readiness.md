# Plan Readiness

実装を始める前に、plan が今の repo と依頼に合っているかを確かめる。古い plan のまま実装すると、もう存在しない前提の上にコードを書くことになるため。

## Ready

次がすべて揃っていれば、そのまま実装に進める。

- Goal、scope、non-goals、対象ファイル、手順、検証が明確。
- Status、Last updated、Current state、Next actions、Implementation Handoff がある。
- 今の repo、schema、routes、UI、tests と矛盾しない。
- package / library / SDK / CLI の version が latest の原則と矛盾しない。古い version には、互換性の制約と解除の条件が書かれている。
- accepted slice、touched surface、changed behavior に P0/P1 の findings が残っていない。
- AskUser が必要な判断が残っていない。`## Review Findings` の中の `Decision Log:` で始まる行は、planner が解決済みの代行判断なので、未解決の判断や blocked の理由には数えない。

## Recoverable stale

plan が古くても、自分で直して進めてよい場合がある。code path、test 名、route、軽微な docs の構成、検証 command が変わっただけで、今の repo / docs / 実行確認で解消できる時。plan の TODO / AskUser / assumption が、product の判断ではなく調査不足や古い記述から来ている時。accepted slice の scope、UX、data model、security、production の振る舞いを変えずに直せる時。

この場合は、実装の前に active plan / handoff を更新し、必要なら readiness check をもう一度走らせて、次の安全な slice へ進む。ユーザーに聞いても、答えは repo を見れば分かることだから。

## Blocked stale

次の場合だけ、実装せずにユーザーへ返す。どれも repo を読んでも決まらず、ユーザーか組織の判断が要るため。

- 最新の依頼と矛盾し、どちらの scope を優先するかの判断が要る。
- implementation-plan と abstract-plan が矛盾する。
- active に見える plan が複数あり、ユーザーの明示も repo の慣習もなく、source of truth を決められない。
- product、business、security、data retention、billing、production rollout、breaking change の判断が要る。
- accepted slice を超える大きな設計変更が要る。
- production、billing、auth provider、cloud resource、secret、破壊的な DB に触る必要があるが、明示の依頼がない。

返す時は、plan と実態の差、推奨案、代替案、回答がないと進められない理由を示す。
