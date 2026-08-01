__NOTOC__
* コマンドライン(コンソール or シェル or ターミナル)だけで全ての操作ができます
* VSCodeならCtrl+@でターミナル開くのでそこでやるといいかも
* <code>git --version</code>でバージョン出てこなかったらgitがインストールされてないのでインストールしてください

<!-- ----------------------------------------------------------------------------------------------------------------------------------- -->

<br><br>
== 単語の意味 ==
<blockquote>
   <code>リポジトリ</code> : プロジェクトの全てが詰まったフォルダみたいなもの。ブランチ、変更履歴、タグ、ソースコードなど作業の全てを含んでいる。<br/>
   ┣ <code>リモートリポジトリ</code> : Github等、インターネット上にあるリポジトリ。<br/>
   ┗ <code>ローカルリポジトリ</code> : 自分のパソコンにあるリポジトリ。<br/>
   <code>ワークツリー</code> : ソースコードが入っている作業ディレクトリのこと。<br/>
   <code>gitフォルダ, gitディレクトリ</code> : リポジトリの内、gitによって追加される変更履歴やブランチなどの情報を含んだファイルが入っているフォルダ。ワークツリーは含んでいない。<br/>
   <code>リリース</code> : プログラムをパッケージ化してユーザーが利用しやすいようにしたもの、又はすること。<br/>
   <code>タグ</code> : 主にバージョン管理に使われる。完成したもしくは一区切りついたタイミングのプログラムを保持しておくことができる。リリースのときは必ず使う。<br/>
   <code>origin</code> : リモートリポジトリのニックネーム。詳しくは[リモートリポジトリを登録する]を見てください。<br/>
</blockquote>
<!--  -->

<!-- ----------------------------------------------------------------------------------------------------------------------------------- -->

<br><br>
= よく使うコマンド一覧と説明 =
<!-- == Githubに情報等を送信する == ==  Githubから情報とかをダウンロードする == <br><br> -->
== Github関連 ==
=== リモートリポジトリをローカルにコピーする <code>git clone</code> ===
* 例 : <code>git clone https://github.com/uuu/rrr</code>
** uuuさんのrrrリポジトリがこのコマンドを実行した場所に複製される。
* <code>--bare</code>オプションを付けるとワークツリーのないリポジトリ、gitディレクトリだけが複製される。
** 例 : <code>git clone --bare https://github.com/uuu/rrr</code>
** 通常の作業には使えないのでただgitファイルが欲しいときに使う。
* 既にclone等で持ってきたローカルリポジトリがあり、それをリモートリポジトリで更新したい場合は<code>git pull</code>を使う。

=== リモートリポジトリを登録する <code>git remote add</code> ===
* 例 : <code>git remote add origin https://github.com/uuu/rrr</code>
** 分かりやすいようにざっくり言うと<nowiki>https://github.com/uuu/rrr</nowiki>がoriginに代入される。(origin = <nowiki>https://github.com/uuu/rrr</nowiki> になる)
** 厳密に言うと代入ではない。ローカルリポジトリが使うリモートリポジトリの枠にoriginという名前で<nowiki>https://github.com/uuu/rrr</nowiki>を登録している、といった感じなのでURLの代わりとして使えないことがある。
*** 例えばclone originはリモートに関する設定を参照する仕組みがないのでできない。
** 名前を変えれば複数登録できる。originという名前は使わなくてもいい。origin1だったりmainoriginだったり好きな名前にするといい。

=== ローカルリポジトリの新しい変更履歴をリモートリポジトリへ送信する <code>git push</code> ===
* 例1 : <code>git push origin main</code>
** この場合リモートリポジトリであるoriginのmainブランチにローカルリポジトリのmainブランチのコミットが送信される。
** origin mainがorigin fooならローカルもfooブランチが使われる。
* 例1 : <code>git push origin</code>
** この場合は今居るブランチを使ってそれに対応するoriginのブランチが更新される。
* 例3 : <code>git push</code>
** 上流ブランチの設定がされている場合はそのブランチになる。
* originの部分はURLでもいい。
* 送信先のリポジトリへの編集権限がないと<code>fatal: unable to access 'https://github.com/uuu/rrr/': The requested URL returned error: 403</code>みたいなエラーが出てできない。
* <code>--mirror</code>オプション : リモートリポジトリをローカルリポジトリに置き換える。
** 例 : <code>git push --mirror https://github.com/uuu/rrr.git</code>
** ローカルリポジトリ側に合わせた同期がされるのでリモートリポジトリにあってローカルリポジトリにはないブランチがあったりするとそれは消える。
* <code>--all</code>オプション : 全ブランチを対象にする。
** 例 : <code>git push origin --all</code>
* <code>-u</code>オプション : upstreamを設定するする
** 例 : <code>git push -u origin main</code>


<!-- ----------------------------------------------------------------------------------------------------------------------------------- -->
<br><br>
== ブランチへの変更とか移動とか ==
<blockquote>
   ブランチ : 作業の歴史からなる世界線みたいなもの。基本は1つだけど枝分かれすることがある。<br/>
   ┗ 何に使うの? : リリース時に実装されるか分からない試験的な作業をするときとかメインのバージョン。<br/>
   個人で開発してるなら多くても5つくらいに収まると思う。
</blockquote>

=== ブランチの作成\名称変更 <code>git branch</code> ===
* 例 : <code>git branch aaa</code>
** 新しくaaaというブランチを作る
** ブランチの移動はされない。
* <code>-M</code>のオプションを付けると現在のブランチの名前が指定した名前へ強制的に変更される。同名のブランチがあったら上書きされるので注意。
** 例 : <code>git branch -M bbb</code> aaaという名前のブランチに居る状態でやるとaaaがbbbに変更される。

=== ブランチの移動 <code>git switch</code> ===
* 例 : <code>git switch aaa</code>
** aaaという名前のブランチがあればそこに移動する。なければ<code>fatal: invalid reference: aaa</code>(何かが間違っていて失敗した)というエラーが出る
* <code>-c</code>のオプションを付けると新しくブランチを作ってからそこに移動する。
** 例 : <code>git switch -c bbb</code> bbbという名前のブランチを新しく作ってからそこに移動される。
*** 既に存在しているブランチを指定している場合は<code>fatal: a branch named 'bbb' already exists</code>というエラーが出る

=== ブランチの結合 <code>git merge</code> ===
* 例 : <code>git merge aaa</code>
** 現在のブランチにaaaブランチを結合する。今bbbブランチに居るならaaaブランチがbbbブランチに統合される。

=== リモート追跡ブランチの更新 <code>git fetch</code> ===
* 例 : <code>git fetch origin bbb</code>
** originのbbbブランチを使ってリモートにあるorigin/bbbというリモート追跡ブランチを更新する
*** originにbbbブランチがないと<code>fatal: couldn't find remote ref bbb</code>というエラーが出る

=== リモートリ追跡ブランチを最新の状態してそれを今のブランチに統合する <code>git pull</code> ===
<blockquote>
fetchとmergeの組み合わせたのがpull。基本はmergeだが設定によってはrebaseになる場合がある。
</blockquote>
* 例 : <code>git pull origin aaa</code>
** aaaという名前のリモート追跡ブランチを更新してそれを現在のブランチに結合

<!-- ----------------------------------------------------------------------------------------------------------------------------------- -->
<br><br>
== gitリポジトリを作成する <code>git init</code>==
* このコマンドを実行したフォルダに.gitディレクトリを追加する。
** gitのコマンドのほぼ全ては.gitディレクトリがないと<code>fatal: not a git repository (or any of the parent directories): .git</code>みたいなエラー吐かれて動かないのでまず最初に実行しよう。

<!-- ----------------------------------------------------------------------------------------------------------------------------------- -->
<br><br>
== コミット関連 ==
<blockquote>
   <code>コミット</code> : リポジトリにファイルの履歴を追加すること。<br/>
   <code>ステージ</code> : コミットはここにあるファイルだけをリポジトリに記録する。別名ステージングエリア。<br/>
   <code>ステージング</code> : ステージに登録すること。<br/>
</blockquote>

=== ファイルをステージングする<code>git add</code> ===
* 例 : <code>git add .</code>
** 変更があった全てのファイルをステージに追加する

=== ファイルの変更をリポジトリに記録する <code>git commit</code> ===
<blockquote>
   <code>-m</code>オプションつけてコメントを一緒にしないとvimエディタが開かれてコメント書かされる(面倒くさい)からつけよう<br/>
   <code>-a</code>オプションを付けるとリポジトリに登録されているファイルのステージングを自動でやってくれる。新規のファイルはリポジトリに登録されていないのでgit addをしないといけない。<br/>
</blockquote>
* 例 : <code>git commit -a -m "abcdeを変更"</code>
** 前回コミットしたときと比べて変わったところが記録される。
