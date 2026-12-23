# Testing Verification

## 基本

verification の量は、changed behavior、touched surface、失敗した時の影響に比例させる。実行できる check をすべて回しても品質の証明にはならず、時間と context を使うだけになる。repo が明示する必須の gate、ユーザーが指定した gate、accepted plan の completion gate を先に満たし、それ以外は下の検証レベルから最小の十分な組み合わせを選ぶ。変更に近い test から始め、typecheck、lint、unit、integration、E2E、build から関係するものを選ぶ。

Biome などの速い format / lint は、編集の後か completion の前に走らせる。Knip などの dependency / unused exports / unused files の解析は、package、exports、entrypoint、config、build graph を触った時か、複数ファイルの slice の handoff 前に走らせる。全体を解析する check を編集のたびに走らせると、無関係な警告が増えるため。every-edit hook で雑音が増えるなら、CI か handoff 前の gate に寄せる。

成功の根拠は、実際の結果で確かめる。mock だけでの成功を本番の導線の成功として扱わない。CLI や tool の成功メッセージ（"Pushed N files." のような自己申告）だけを根拠にせず、生成物の確認、個別の再実行、実接続で裏を取る。失敗した verification は、原因、対応、残るリスクを記録する。

platform runtime / bindings、標準の `dev` command、またはそれに依存する feature を変えたら、API、assets、database、storage、media、AI、queue のうち今回関係する binding の contract を実際に通す。frontend と backend/runtime の dev server を分けた構成、proxy port、local だけの binding は、production とは形の違う verification として扱う。その経路を変えたり評価したりした時は、限界を report に残し、統合した dev か live binding での確認を別の gate にする。変更した feature が remote binding や実接続でしか動かない外部 service に依存するなら、その接続を確かめるまで feature-ready と報告しない。外部 service に触れない変更には、実接続の確認を足さない。

## 検証レベル

- Level 0 — docs、comment、実行されない metadata だけ: diff、リンク、構造の validation。runtime test や E2E は足さない。
- Level 1 — 局所的で低リスクな code、copy、isolated style: 対象の lint / typecheck / unit。見た目が変わる時だけ、affected route の targeted browser smoke。full E2E は実行しない。
- Level 2 — component の interaction、layout、responsive、client state: affected route と changed state を browser で確かめる。desktop と mobile の両方が必須なのは、breakpoint、responsive layout、touch interaction を変えた時だけ。
- Level 3 — route / query、back / reload、auth / permission、persistence、frontend と backend の境界、重要な導線: changed flow の targeted E2E か、同等の実操作。関係する state と viewport だけを選ぶ。
- Level 4 — 共有の routing/runtime、複数の重要な導線、migration、billing、破壊的な操作、release candidate、または repo / ユーザーが full suite を求めた時: 関係する full E2E / integration の gate を closure の前に実行する。

browser tool や Playwright が使えるという理由だけで level を上げない。

用語:

- `targeted browser smoke`: affected route / state を一度通し、表示、主な操作、console を局所的に確かめる。自動化された spec がなくてもよい。
- `targeted E2E`: changed critical flow に絞った spec、project、grep、test filter を実行する。
- `full E2E`: repo の E2E suite 全体か release gate。UI 変更すべての既定にはしない。

## 調査の規律

framework や library のバグだと断定する前に、公式 docs、Context7、web で裏を取る。外部 library との連携を実装・debug する時は、まず公式 CLI が生成する参照実装か、公式 docs の推奨形を確かめ、内部 source の深掘りや workaround は最後の手段にする。ほとんどの場合、原因は使い方の側にあるため。`command not found` が出ても、すぐ「未 install」と決めず、PATH と既存のセットアップ手順を確かめる。

CI を待つ時は、`sleep N && <status 確認>` のような polling をせず、`gh run watch` のような CI tool の watch 系 command を使う。

## UI

Web UI は、affected route の changed behavior を実 browser か既存の targeted E2E で確かめる。無関係な主要導線まで毎回通さない。screenshot は見た目の判断が要る変更に使う。desktop と mobile の両方を見るのは、responsive behavior、breakpoint、touch target、長い文言、狭い container に影響する時だけ。

route / query、navigation、work state を変えたら、関係する browser back / forward、reload、direct URL、URL share、login 後の復帰を選んで確かめる。copy や isolated style の変更では求めない。route-state の不具合の severity と scope の扱いは、`ui-implementation.md` の During Implementation に従う。認証、権限、onboarding、tenant selection の gate は、その gate か復帰の導線を変えた時に targeted E2E で確かめる。loading、empty、error、success、disabled、permission の state は、変更した state か regression の risk がある state だけを確かめる。

日本語の不自然な改行、文字切れ、重なり、ボタン内の窮屈な文字も見る。`ui-implementation.md` の Completion QA のうち touched surface に関係する項目を通し、UI の良し悪しの基準は planner の `ui-ux.md` に従う。判断材料と CTA、視線の移動、tap target、操作後の結果の copy、内部用語の露出、説明の量は、今回変えた要素と viewport に絞って見る。

browser verification を実行したら、Completion report に route、viewport、browser または tool、screenshot / trace の path（残した時）、確かめた state、確かめていない state、残るリスクを書く。screenshot や trace は、見た目の差分、失敗の分析、handoff に価値がある時だけ保存する。保存しなかった理由は書かなくてよい。

## 再検証

review round の途中で直した後は、その finding と verification の差分に最も近い check を再実行する。reviewer の再実行と、full E2E suite の再実行は別のものとして扱う。選んだ full E2E / release gate は、closure の前に一度実行する。その後の修正が対象の導線、共有の fixture、runtime、test setup に影響した時だけ、もう一度実行する。full suite の一部が失敗したら、失敗した spec を targeted に直して確かめ、最後に必要な closure gate を再実行する。

Playwright を使う時は、失敗の分析に使えるよう trace を残す設定にする。
