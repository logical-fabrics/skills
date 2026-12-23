# Data And Migrations

既存の repo の ORM、migration、validation、schema、package、config に合わせる。Drizzle / Zod は、greenfield か既存の選定がない場合の planner 側の既定候補で、既存の repo には持ち込まない。仕組みが 2 つ並ぶと、どちらが正本か分からなくなるため。

raw SQL は使わない。例外は、既存の ORM / query builder で表せない DB 固有の機能、明確な性能要件、一時的な migration、検証用の read だけ。ユーザー入力を SQL 文字列に連結することは、例外なく行わない。SQL injection の原因になるため。

## Schema changes

schema を変える時は、schema reviewer を入れる。将来のための column、汎用の key-value、使われない enum / status、過剰な履歴 table は、今の要件が求めない限り作らない。消すのは作るより難しいため。migration、backfill、rollback か forward-fix、index、constraint、既存データ、権限への影響を確かめ、schema と runtime の validation / API contract のどちらが source of truth かをはっきりさせる。
