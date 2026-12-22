# APIのエラー形式（Problem Details）

APIがエラーを返すとき、本文に何をどんな形で入れるかの話です。標準として RFC 9457（Problem Details for HTTP APIs）があり、独自の形を使う会社も多くあります。どちらを選んでも、守るべきことはほぼ同じです。

## なぜ本文が要るのか

HTTPのステータスコードだけでは、理由が足りないことがあります。403 だけを見ても、残高が足りないのか、権限がないのかは分かりません。

本文には、読み手が2種類います。

- **人**: 何が起きたか、どう直せばよいかを読む
- **プログラム**: どの種類のエラーかを見て、処理を分ける

この2つを別の項目に分けるのが、よいエラー形式の中心です。

## RFC 9457 の形

[RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.txt) は RFC 7807 を置き換えた標準です。Content-Type は `application/problem+json` です。RFCに載っている例を示します。

```http
HTTP/1.1 403 Forbidden
Content-Type: application/problem+json

{
  "type": "https://example.com/probs/out-of-credit",
  "title": "You do not have enough credit.",
  "detail": "Your current balance is 30, but that costs 50.",
  "instance": "/account/12345/msgs/abc",
  "balance": 30,
  "accounts": ["/account/12345", "/account/67890"]
}
```

| 項目 | 中身 | 主な読み手 |
| --- | --- | --- |
| `type` | エラーの種類を表すURI。省略すると `about:blank` とみなされる | プログラム |
| `title` | 種類の短い説明。同じ種類なら毎回同じ文にする（翻訳は別） | 人 |
| `status` | HTTPのステータスコード。実際の応答と同じ値にする | 人・プログラム |
| `detail` | 今回何が起きたかの説明。直し方が分かるように書く | 人 |
| `instance` | 今回の発生を指すURI | 人・プログラム |
| それ以外 | 種類ごとに足せる拡張。例の `balance` と `accounts` | プログラム |

5つの項目に必須のものはありません。知らない拡張を受け取ったクライアントは、無視することになっています。そのため、拡張は後から足せます。

### 独自の type を作るか

ステータスコードだけで意味が通じるなら、作らなくてかまいません。`type` を `about:blank` にし、`title` は `Not Found` のようなステータスの名前にします。RFCも、PUT に対する 403 のように見れば分かるものに、専用の種類はおそらく要らないとしています。

作るのは、クライアントが種類を見て処理を変えるときです。その場合は、URI・`title`・使うステータスコードの3つを文書に書きます。

### 入力の誤りを複数返す

同じ種類の誤りが複数あるときは、拡張の配列にまとめられます。次もRFCの例です。

```json
{
  "type": "https://example.net/validation-error",
  "title": "Your request is not valid.",
  "errors": [
    { "detail": "must be a positive integer", "pointer": "#/age" },
    { "detail": "must be 'green', 'red' or 'blue'", "pointer": "#/profile/color" }
  ]
}
```

種類の違う問題が同時に起きたときは、いちばん重要か急ぎのものを1つ返すことが勧められています。

## 各社の形

| | 形 | プログラムが見る項目 |
| --- | --- | --- |
| [Zalando](https://opensource.zalando.com/restful-api-guidelines/#176) | RFC 9457（必須） | `type` |
| [Google](https://google.aip.dev/193) | 独自。`error` の中に `code`・`message`・`status`・`details` | `details` の中の `reason` と `domain` の組 |
| [Microsoft Azure](https://github.com/microsoft/api-guidelines/blob/vNext/azure/Guidelines.md) | 独自。`error` の中に `code`・`message` など | `code`（`x-ms-error-code` ヘッダーにも同じ値） |
| [Stripe](https://docs.stripe.com/api/errors?lang=curl) | 独自。`type`・`code`・`message`・`param` など | `type` と `code` |

フレームワークでは、[Spring](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-rest-exceptions.html) と [ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/error-handling-api?view=aspnetcore-10.0) が Problem Details に対応しています。

RFC 9457 に沿っていても、`type` の扱いは分かれます。RFCは、開くと説明が読める絶対URIを勧めています。Zalando は、URLは長く保ちにくいという理由で、開けることを前提にしない `/problems/out-of-stock` のような相対URIを使います。

## どの形でも守ること

- **文章をプログラムに解析させない**: 判定や表示に使う値は、別の項目で渡す。RFC 9457 は `detail` を解析すべきでないとし、Google は `message` に埋め込んだ動的な値を `metadata` にも入れることを必須にしている
- **種類を表す値は変えない**: クライアントが比較に使うので、APIの約束の一部になる。Azure は、エラーコードは将来も変えられないと明記している
- **内部の情報を出さない**: スタックトレースなどは、攻撃の手がかりになる。詳細はサーバーのログに残す
- **ステータスコードも正しく返す**: 200 で返して本文にだけエラーと書くと、本文の形を知らないプロキシや監視ツールは成功とみなす
- **クライアントは、決めた形で返らない場合にも備える**: 途中のプロキシやロードバランサーが返すエラーは、アプリの形にならない

## どちらを選ぶか

新しく作るAPIで、決まった形がまだないなら、RFC 9457 が無難です。項目の意味を自分で決めずに済み、足りない分は拡張で足せます。

すでに独自の形があるなら、急いで変える必要はありません。RFC 9457 自身も、既にある形式を置き換えるためのものではないと書いています。エラーの形を変えると、それを読んでいるクライアントが壊れます。
