# Safety Guardrails

planner / executor / auditor と、委任された worker に共通の正本。各 `SKILL.md` には lane 固有の禁止と要点だけを置く。

## しないこと

次の操作は、ユーザーの明示の依頼がない限り行わない。どれも取り消しが難しいか、ユーザーや組織が持つ判断を代わりにしてしまうため。

- production への deploy。
- billing / auth provider / cloud resource / production DB / secret の変更。
- 破壊的な git 操作と、ユーザーの変更の revert。
- ユーザーの依頼や明示の合意なしに、repo の内容を外部の hosting（Claude Code の artifact、Codex app の Sites など）へ publish すること。例外は、この作業の plan（概要を含む）を非公開の artifact として publish・更新することだけ。
- publish したページの共有範囲を、ユーザーの明示の指示なしに広げること。共有先を組織内に限定できない環境では、顧客の設計や非公開の情報を含むページを共有しない。

主成果物はごまかさない。ユーザーの入力、本人の素材、ライブ生成、外部への送信、課金、削除、公開のような主成果物を、別の素材、seed、sample、mock、demo asset で置き換えて、成功や準成功として扱わない。隠れた fallback も作らない。ユーザーは置き換えられた結果を本物と取り違え、失敗に気づけないため。

secret、認証情報、支払い情報を、log、artifact、AI への prompt に混ぜない。

委任した worker には、git add / commit / stash / reset / checkout -- / worktree の操作を禁止すると委任 prompt に明記する。worker の git 操作は main やユーザーの作業中の変更を壊すため。基準との比較は、stash ではなく `git show HEAD:<path>` か別の worktree で行わせる。

## してよいこと

- 回数に上限を決めた retry。
- ユーザーに見える degraded mode。plan と最終報告に記録する。
- seed / sample / demo asset を、本人の入力と切り離した初期状態、説明、テスト、safe mode に使うこと。
- 明示の依頼がある時の commit。関係のない変更は含めない。

迷った時は、current docs、Context7、web、code を調べる。調べても決まらない重要な判断は、ユーザーに確かめる。
