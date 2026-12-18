# フラクショナルインデックス（Fractional Indexing）

リストの並び順を、「どの2つの値の間にも、必ず新しい値を作れる」キーで持つ方法です。並べ替えや途中への挿入をしても、更新するのは動かした1行だけで済みます。

## どんなときに使うか

ユーザーが自由に並べ替えられるリストを、データベースの行として保存するときに使います。

- サイドバーのページツリーを、ドラッグ＆ドロップで並べ替える
- カンバンボードのカードを、列の途中に動かす
- 「ここに新規作成」で、既存の項目の間に新しい項目を作る

## 連番で持つ場合の問題

並び順を `1, 2, 3` のような連番で持つと、途中に挿入したときに後ろの行をすべて振り直す必要があります。

```
買い物メモ   position = 1
読書ノート   position = 2
旅行計画     position = 3
```

「旅行計画」を1番目と2番目の間に動かすと、旅行計画を2にし、読書ノートを3にずらします。項目が100個あれば、1回の移動で最大100行を更新することになります。更新する行が多いほど、処理が重くなり、同時に編集したときに衝突しやすくなります。

## 考え方：間の値を作る

連番ではなく、前後の値の「間」の値を振ります。1と2の間に入れるなら1.5、1と1.5の間なら1.25です。

```
買い物メモ   position = 1
旅行計画     position = 1.5   ← ここだけ変更
読書ノート   position = 2
```

動かした項目の1行を更新するだけで済み、ほかの行には触れません。

## 小数ではなく文字列を使う理由

浮動小数点数（64ビットのdouble）で持つと、同じ場所に挿入を繰り返すうちに精度が尽きます。1と2の間を半分にし続けると、50回ほどで2つの値を区別できなくなります。

そのため実際には、キーを文字列で持ち、文字列の辞書順（バイト順）で並べます。文字列なら桁をいくらでも伸ばせるので、どの2つのキーの間にも必ず新しいキーを作れます。Figmaは、子要素の並び順をこの方法で持っていると公開しています（[Realtime Editing of Ordered Sequences](https://www.figma.com/blog/realtime-editing-of-ordered-sequences/)）。

## 実装例：David Greenspan のアルゴリズム

よく使われる実装に、David Greenspan の記事 [Implementing Fractional Indexing](https://observablehq.com/@dgreensp/implementing-fractional-indexing) と、それをもとにしたライブラリ [rocicorp/fractional-indexing](https://github.com/rocicorp/fractional-indexing)（JavaScript、ほかの言語への移植あり）があります。

キーは `0-9A-Za-z` の62種類の文字でできた文字列で、「整数部」と「小数部」に分かれています。

- 整数部は、桁数を表す先頭の1文字と数字で構成されます。`a0`, `a1`, …, `az` の次は `b00` のように、先頭の文字が変わって桁が増えます。小文字始まりが正の数、大文字始まりが負の数にあたり、`a0` より前には `Zz` が来ます。
- 小数部は、2つのキーの間に挿入するときに後ろへ伸びる部分です。

ライブラリ（v4.0.0）での実際の出力は次のとおりです。

| 操作 | 結果 |
|---|---|
| 空のリストに最初のキー | `a0` |
| 末尾に追加を続ける | `a1`, `a2`, …, `az`, `b00`, … |
| 先頭に追加（`a0` の前） | `Zz` |
| `a0` と `a1` の間 | `a0V` |
| `a0` と `a0V` の間 | `a0G` |
| `a0V` と `a1` の間 | `a0l` |

末尾への追加は整数部が増えるだけなので、キーはほとんど伸びません。

## 注意点

### キーは伸びることがある

同じ場所に挿入を繰り返すと、キーは少しずつ長くなります。上のライブラリで `a0` の直後に100回続けて挿入すると、キーは19文字（`a000000000000000004`）になりました。62進数なので、およそ6回の挿入で1文字伸びる計算です。

人が手で並べ替える程度の用途なら、問題になることはまずありません。気になる場合は、まれにリスト全体のキーを振り直す（リバランスする）方法があります。

### データベースの照合順序（collation）に気をつける

キーは「バイト順」で比較する前提で作られています。ところが、データベースの文字列比較は照合順序に従うため、大文字と小文字を同じ扱いにするような順序だと、並びが崩れます。

PostgreSQL 18 の公式Dockerイメージ（既定の照合順序は `en_US.utf8`）で確かめると、次のようになりました。

```sql
SELECT string_agg(k, ' ' ORDER BY k COLLATE "en_US.utf8")
FROM unnest(ARRAY['a0','Zz','a0V','a1']) k;
-- a0 a0V a1 Zz   ← Zz は a0 より前に来るはずなのに、最後になる

SELECT string_agg(k, ' ' ORDER BY k COLLATE "C")
FROM unnest(ARRAY['a0','Zz','a0V','a1']) k;
-- Zz a0 a0V a1   ← 正しい順
```

PostgreSQLでは、列の定義で `COLLATE "C"` を指定しておくと安全です。

```sql
CREATE TABLE pages (
    id        uuid PRIMARY KEY,
    parent_id uuid REFERENCES pages (id),
    sort_key  text COLLATE "C" NOT NULL
);
```

### 同時に同じ場所へ挿入すると、キーが重なる

2人が同時に、同じ2つの項目の間へ挿入すると、両方が同じキーを作ることがあります。対策には次のようなものがあります。

- 親と並び順キーの組に一意制約を付け、重なったら作り直す
- キーの末尾にランダムな文字を足して、重なりにくくする
- キーが同じときは、IDなど別の列で順番を決める

1人で使うアプリなら、一意制約を付けておく程度で十分です。

## まとめ

- 並び順を「間に値を作れる」キーで持つと、並べ替えや挿入で更新するのは1行で済む
- 小数は精度が尽きるので、文字列キーを辞書順で比較する
- データベースではバイト順で比較させる（PostgreSQLなら `COLLATE "C"`）
- キーの伸びと同時挿入の重なりは、用途に応じて対策する

## 参考

- [Realtime Editing of Ordered Sequences](https://www.figma.com/blog/realtime-editing-of-ordered-sequences/)（Figma）
- [Implementing Fractional Indexing](https://observablehq.com/@dgreensp/implementing-fractional-indexing)（David Greenspan）
- [rocicorp/fractional-indexing](https://github.com/rocicorp/fractional-indexing)
