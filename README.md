# knowledge

技術的な知見を、自分の学習メモとして雑に置いておく場所です。調べながら書いたものなので、正確さや網羅性は保証しません。間違いに気づいたら直していきます。

1つのテーマを1つのファイルに書き、分野ごとのディレクトリに置きます。

## 一覧

| 分野 | テーマ | こんなときに読む |
| --- | --- | --- |
| 会計（accounting） | [補助科目と取引先の違い](accounting/sub-accounts-and-partners.md) | 補助科目と取引先のどちらで管理するか迷ったとき。仕訳の付け足しの情報をデータのどこに持たせるか決めるとき |
| AI（ai） | [CLAUDE.mdの書き方と置き場所](ai/claude-md.md) | Claude Code への指示をどこに書くか迷ったとき。書いたルールが効いていないとき。手元とクラウドの両方で同じルールを使いたいとき。プロジェクト機能で複数のリポジトリのルールをどう置くか決めるとき |
| API（api） | [エラー形式（Problem Details）](api/error-format.md) | APIのエラーの本文をどんな形にするか決めるとき。RFC 9457 と独自形式で迷ったとき |
| API（api） | [HTTPメソッドとステータスコード](api/methods-and-status.md) | 400と422、409と412、403と404のどれを返すか迷ったとき。POST・PUT・PATCHを選ぶとき |
| API（api） | [バージョニングと互換性](api/versioning.md) | 公開したAPIを変えるとき、使っている側が壊れないか確かめたいとき。バージョンをURL・ヘッダーのどこに入れるか迷ったとき |
| API（api） | [ページング](api/pagination.md) | 一覧を返すAPIを作るとき。オフセットとカーソルのどちらにするか迷ったとき |
| API（api） | [冪等性と Idempotency-Key](api/idempotency.md) | 送り直しや二度押しで、注文などが二重に作られるのを防ぎたいとき |
| API（api） | [GraphQL](api/graphql.md) | GraphQL が何かを知りたいとき。REST と GraphQL のどちらでAPIを作るか迷ったとき |
| 設計（architecture） | [CRDT](architecture/crdt.md) | 複数人の同時編集を作るとき。楽観的ロックとどちらにするか迷ったとき |
| 設計（architecture） | [ビジネスルールの見分け方](architecture/business-rules.md) | あるコードをドメイン層に置くか、外側（DB・HTTP）に置くか迷ったとき |
| 設計（architecture） | [Notionの編集の保存の仕組み](architecture/notion-editing-model.md) | エディタの保存処理を作るとき。Notionが速く感じる理由を知りたいとき |
| データベース（database） | [フラクショナルインデックス](database/fractional-indexing.md) | ドラッグで並べ替えられるリストの順番を、DBに保存するとき |
| データベース（database） | [楽観的ロック](database/optimistic-locking.md) | 同じデータを同時に保存されたとき、後の保存で上書きされないようにしたいとき |
| Git（git） | [git switch と git restore](git/switch-and-restore.md) | `git checkout` との違いを知りたいとき。ブランチの切り替えとファイルの巻き戻しを取り違えたくないとき |
| Git（git） | [公開リポジトリに非公開の情報を残さない](git/public-repo-private-info.md) | 公開と非公開のリポジトリを同じ作業でさわるとき。公開リポジトリのPRやコメントに非公開の情報を書いてしまったとき |
| テスト（testing） | [DAMPなテスト](testing/damp-tests.md) | テストの重複をまとめるか迷ったとき。補助関数やループをテストに入れたくなったとき |
| 文字列（text） | [文字列の位置の数え方](text/string-positions.md) | 「何文字目」をブラウザとサーバーでやり取りするとき。UTF-8とUTF-16の違いを知りたいとき |
