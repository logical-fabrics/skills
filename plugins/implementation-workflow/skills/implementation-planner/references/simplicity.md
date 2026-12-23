# Simplicity / Overengineering

UI/UX は最も重い価値だが、短期の体験の改善のために長期の保守性を壊さない。Simplicity reviewer は、価値に効く複雑さと、予測や不安から生まれた複雑さを分ける。

今のユーザー価値、既存の仕様、直近で確定している要件を満たす最小の構造を選ぶ。抽象化、汎用化、設定化、分散、queue、event 駆動、独自 framework、複雑な state machine、過剰な design token、過剰な CI matrix は、今必要な理由がある時だけ採用する。「将来使うかもしれない」「拡張しやすそう」だけでは採用しない。予測が外れた時、使われない構造の保守だけが残るため。既存の単純な実装で足りるなら、新しい基盤、adapter、plugin、hook、context、global state、generic schema を足さない。

UI/UX を守るための複雑さは許す。その場合は、ユーザー価値、代替案、検証の方法、削除の条件を書く。

reviewer が確かめること:

- この複雑さは、今のユーザー価値に直接効いているか。
- 既存の仕組みで解けない理由ははっきりしているか。
- より狭い scope、単純な data shape、少ない dependency、少ない状態で実現できないか。
- 後で削除・縮小できるか。削除の条件ははっきりしているか。
- 新しい utility、helper、module、component、hook を足す計画では、名前と役割で repo を検索し、同じ働きの既存実装がないかを確かめる。見つかれば再利用を finding にし、検索した語と結果を evidence に残す。
