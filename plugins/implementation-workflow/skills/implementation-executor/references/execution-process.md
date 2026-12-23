# Execution Process

始める前に dirty worktree を確かめ、ユーザーや他の agent の変更は戻さない。git worktree を新しく作った時は、.gitignore された自動生成ファイル（型定義、route tree の生成物など）と、worktree ローカルの DB state を作り直す。忘れると、tsc や e2e が失敗して初めて気づくことになる。

既存の命名、format、test、UI の pattern を読み、最小の coherent な slice を決める。main が直接やるか worker に渡すかは `review-and-parallelism.md` の Delegation Value Test で決める。どちらでも、source of truth、scope / risk、assignment、diff と evidence の受入、active plan / handoff は main が持つ。

format / lint の post-edit hook がある repo では、編集の後に Biome などの速い局所の整形と lint を走らせ、自動修正が入ったら差分を確かめる。Knip のような全体の解析（dependency / unused exports / unused files）は every-edit hook にせず、package、exports、entrypoint、config、build graph を触った slice の完了時か、handoff 前の quality gate で走らせる。

失敗したら原因を読む。安易な fallback、skip、mock、snapshot の更新で成功扱いにしない。失敗が隠れ、後でもっと高くつくため。plan が seed / sample / demo asset でユーザーの主成果物を置き換える設計なら、そのまま実装せず、失敗の表示と復旧の導線に直すか、plan lane / audit lane に戻す。

dev server、platform runtime、binding の設定を触る時は、標準の `dev` command を production に近い統合の入口にする。frontend と runtime を別々に起動する proxy 構成や、外部 binding を外した local だけの経路は、既定として残さない。production と違う経路で動いても、本番で動く証拠にならないため。今回変えた feature が、local simulator のない external service / media / AI / storage の binding に依存するなら、標準の dev で remote binding か実接続を使い、つながっていなければ feature-ready と報告しない。依存しない slice には、実接続の gate を足さない。

scope を広げる必要がある時は理由を示し、必要ならユーザーに確かめる。`git commit` はユーザーが明示的に頼んだ時だけ行う。区切りでの commit を勧めるのは構わない。
