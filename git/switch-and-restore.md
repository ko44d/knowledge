# git switch と git restore

`git checkout` が1つで担っていた2つの仕事を、それぞれ専用のコマンドに分けたものです。Git 2.23（2019年）で入りました。

- `git switch`: ブランチを切り替える
- `git restore`: ファイルを元に戻す

`git checkout` は今も使えます。どちらを使っても結果は同じですが、新しく覚えるなら `switch` と `restore` のほうが、打ち間違いで変更を失う事故が起きにくくなっています。

## なぜ分けたか

`git checkout` には2つのモードがあります（[git-checkout](https://git-scm.com/docs/git-checkout)）。

1. ブランチを切り替える: `git checkout <ブランチ>`
2. ファイルを別の版に戻す: `git checkout <ファイル>`、`git checkout <コミット> <ファイル>`

どちらになるかは、引数がブランチかファイルかを Git が推測して決めます。紛らわしいときはブランチとして扱い、ファイルとして扱わせたいときは `--` を付けます（`git checkout -- file.txt`）。

困るのは、ファイルを戻すモードが**コミットしていない変更を確認なしに捨てる**ことです。ブランチを切り替えるつもりで打った名前がたまたまファイル名と一致した、ブランチ名を打ち間違えた、などの理由でファイルを戻すモードに入ると、作業中の変更が消えます。

Git 2.23 のリリースノートには、「ブランチを切り替えて履歴を進める」ことと「ファイルをインデックスやコミットから取り出す」ことを、1つの `git checkout` から2つのコマンドに分けたと書かれています（[RelNotes 2.23.0](https://github.com/git/git/blob/master/Documentation/RelNotes/2.23.0.adoc)）。コマンドを分けたことで、`switch` はファイルを触らず、`restore` はブランチを切り替えない、という形になりました。

## 対応表

| やりたいこと | checkout | switch / restore |
| --- | --- | --- |
| ブランチを切り替える | `git checkout main` | `git switch main` |
| ブランチを作って切り替える | `git checkout -b feature` | `git switch -c feature` |
| 起点を指定して作る | `git checkout -b feature origin/main` | `git switch -c feature origin/main` |
| 直前のブランチに戻る | `git checkout -` | `git switch -` |
| 特定のコミットを見に行く（detached HEAD） | `git checkout abc1234` | `git switch --detach abc1234` |
| ファイルの変更を捨てる（インデックスの状態に戻す） | `git checkout -- file.txt` | `git restore file.txt` |
| ファイルを特定のコミットの版に戻す | `git checkout abc1234 -- file.txt` | `git restore --source=abc1234 file.txt` |
| `git add` を取り消す | （`git reset file.txt`） | `git restore --staged file.txt` |

`checkout` には「インデックスだけを戻し、作業ツリーの変更は残す」操作がないので、`git add` の取り消しには `reset` を使っていました。`restore --staged` で同じことができるので、「ファイルを戻す」操作が `restore` にまとまります。

## switch が checkout より安全なところ

- **コミットを渡すと断る**: `git switch abc1234` は「ブランチが要る」と言って止まります。detached HEAD にしたいときは `--detach` を明示します。`checkout` はそのまま detached HEAD になるので、気づかずにコミットを積んでしまうことがあります
- **変更が失われる切り替えは止まる**: 未コミットの変更が切り替え先と衝突する場合は中断します。捨ててよいときだけ `--discard-changes` を付けます（[git-switch](https://git-scm.com/docs/git-switch)）。この点は `checkout` も同じですが、`switch` には「ファイルを戻すモード」がないので、打ち間違いでファイルを上書きすることがありません

## restore の「どこを」「何で」戻すか

`restore` は、戻す場所と、戻す元を指定します（[git-restore](https://git-scm.com/docs/git-restore)）。

| オプション | 戻す場所 | 指定しないときの戻す元 |
| --- | --- | --- |
| なし（`--worktree` と同じ） | 作業ツリー | インデックス |
| `--staged` | インデックス | HEAD |
| `--staged --worktree` | 両方 | HEAD |

戻す元は `--source=<コミット>` で変えられます。

`restore` も未コミットの変更を確認なしに捨てます。安全になったのは「ブランチを切り替えるつもりがファイルを戻していた」という取り違えが起きなくなったことで、`restore` 自体を打てば変更は消えます。

## 使えるバージョン

- Git 2.23（2019年8月）で追加。当初は実験的（experimental）なコマンドとされていました
- Git 2.51 のリリースノートで、実験的ではなくなったと明記されました（[RelNotes 2.51.0](https://github.com/git/git/blob/master/Documentation/RelNotes/2.51.0.adoc)）

## checkout はなくならない

Git の破壊的変更の予定をまとめた文書では、`checkout` は「新しい代わりはあるが廃止しない機能」に分類されています。`checkout` はまだ広く使われていて、それがすぐ変わる見込みもないので、3つとも残す、という判断です（[BreakingChanges](https://github.com/git/git/blob/master/Documentation/BreakingChanges.adoc) の「Superseded features that will not be deprecated」）。

古い記事やスクリプトは `checkout` で書かれていることが多いので、両方読めるようにしておくのがよさそうです。
