* コマンドライン(コンソール or シェル or ターミナル)だけで全ての操作ができます
* VSCodeならCtrl+@でターミナル開くのでそこでやるといいかも
* <code>git --version</code>でバージョン出てこなかったらgitがインストールされてないのでインストールしてください
* ファイル編集するときは大体vimエディタが使われるので使い方を知りたいならこれ → [vim基本操作](https://qiita.com/iyoshi/items/af3e789a86796bc151ff)
* [Git公式ドキュメント](https://git-scm.com/docs)
* [Git公式クイックガイド](https://git-scm.com/cheat-sheet)

<!-- ----------------------------------------------------------------------------------------------------------------------------------- -->

<br><br>
## 単語の意味
   > <code>ディレクトリ</code> : フォルダとほぼ同意義<br/>
   > <code>リポジトリ</code> : プロジェクトの全てが詰まったフォルダみたいなもの。ブランチ、変更履歴、タグ、ソースコードなど作業の全てを含んでいる。<br/>
   > ┣ <code>リモートリポジトリ</code> : Github等、インターネット上にあるリポジトリ。<br/>
   > ┗ <code>ローカルリポジトリ</code> : 自分のパソコンにあるリポジトリ。<br/>
   > <code>gitフォルダ, gitディレクトリ</code> : リポジトリの内、gitによって追加される変更履歴やブランチなどのデータが入っているディレクトリ。ワークツリーは含んでいない。<br/>
   > <code>作業ディレクトリ</code> : ソースコードが入っているディレクトリのこと。<br/>
   > <code>リリース</code> : プログラムをパッケージ化してユーザーが利用しやすいようにしたもの、又はすること。<br/>
   > <code>タグ</code> : 主にバージョン管理に使われる。完成したもしくは一区切りついたタイミングのプログラムを保持しておくことができる。リリースのときは必ず使う。<br/>
<!--  -->

<!-- ----------------------------------------------------------------------------------------------------------------------------------- -->

<br><br>
## よく使うコマンド一覧と説明
<!-- == Githubに情報等を送信する == ==  Githubから情報とかをダウンロードする == <br><br> -->

### Gitの設定
<details>
   <summary><code>config</code> Gitの設定(config)を変更する</summary>

   ## <code>git config</code>
   #### オプション
   * <code>--local</code> ローカル設定を変更する
   * <code>--global</code> グローバル設定を変更する
   #### 例
   * <code>git config user.name "user"</code>
      * 個別のリポジトリで使われるローカル設定が変更されるためGitディレクトリがないと使えない。
      * ユーザー名をuserに変更する
      * userのところは好きに変えていい

   * <code>git config user.email "user@example.com"</code>
      * 自分のメールをuser@example.comとする
      * user@example.comとのところは好きに変えていい

   * <code>git config core.sshCommand "ssh -i ~/.ssh/id_ed25519_github"</code>
      * ssh接続のときのコマンドを変える
      * これはid_ed25519_githubという名前のssh鍵を使用したいときに使うやつ

   * <code>git config --local user.name "user"</code>
      * オプションがあるときとないときで動作は変わらない

   * <code>git config --global user.name "user"</code>
      * グローバル設定はローカル設定がないときに使われるもの

   ---

</details>

<!-- ----------------------------------------------------------------------------------------------------------------------------------- -->

<br><br>

### リモートリポジトリ、Github関連
   > <code>origin</code> : リモートリポジトリのニックネーム。詳しくは[git remote add]のところを見てください。<br/>

<details>
   <summary><code>clone</code> リモートリポジトリをローカルに複製する</summary>

   ## <code>git clone</code>
   #### オプション
   * <code>--bare</code> gitディレクトリだけを複製する
   #### 例
   * <code>git clone https&#58;//github.com/uuu/rrr</code>
      * uuuさんのrrrリポジトリがこのコマンドを実行した場所に複製される。

   * <code>git clone --bare https&#58;//github.com/uuu/rrr</code>
      * 通常の作業には使えないのでただgitディレクトリが欲しいときに使う。

   ---

</details>

<details>
   <summary><code>remote add</code> リモートリポジトリを登録する</summary>

   ## <code>git remote add </code>
   #### 例
   * <code>git remote add origin https&#58;//github.com/uuu/rrr</code>
      * 分かりやすいようにざっくり言うと<nowiki>https&#58;//github.com/uuu/rrr</nowiki>がoriginに代入される。(origin = <nowiki>https&#58;//github.com/uuu/rrr</nowiki> になる)
      * 厳密に言うと代入ではない。ローカルリポジトリが使うリモートリポジトリの枠にoriginという名前で<nowiki>https&#58;//github.com/uuu/rrr</nowiki>を登録している、といった感じなのでURLの代わりとして使えないことがある。
         * 例えば<code>clone</code>はリモートに関する設定を参照する仕組みがないのでoriginが使えない。
      * 名前を変えれば複数登録できる。originという名前は使わなくてもいい。Yoriginだったりorangeだったり好きな名前にするといい。

   * <code>git remote add origin git@github.com:uuu/rrr</code>
      * SSHの場合はURLの部分を↑のようにする。uuuは自分のユーザー名、rrrはリポジトリ名に変える。

   ---

</details>

<details>
   <summary><code>remote</code> 登録されているリモートリポジトリを確認する</summary>

   ## <code>git remote</code>
   #### オプション
   * <code>-v</code> <code>--verbose</code> URLも表示する
   #### 例
   * <code>git remote</code>
      * 全てのリモート名を表示する

   * <code>git remote -v</code>
   * <code>git remote --verbose</code>
      * 全てのリモート名とそのURLを表示する

   ---

</details>

<details>
   <summary><code>remote set-url</code> 登録されているリモートリポジトリのURLを編集する</summary>

   ## <code>git remote set-url</code>
   #### 例
   * <code>git remote set-url origin https&#58;//github.com/uuu/aaa</code>
      * originのURLをhttps&#58;//github.com/uuu/aaaに変更する
   ---

</details>

<details>
   <summary><code>remote rename</code> 登録されているリモートリポジトリの名前を編集する</summary>

   ## <code>git remote rename</code>
   #### 例
   * <code>git remote rename origin orange</code>
      * originをorangeに変更する
   ---

</details>

<details>
   <summary><code>remote remove</code> 登録されているリモートリポジトリを削除する</summary>

   ## <code>git remote remove</code>
   #### 例
   * <code>git remote remove origin</code>
      * originを削除する

   ---

</details>

<details>
   <summary><code>push</code> ローカルリポジトリのブランチにあるコミットを対応するリモートリポジトリのブランチへ送信する</summary>

   ## <code>git push</code>
   #### オプション
   * <code>--all</code> 全ブランチを対象にする
   * <code>-u</code> 上流ブランチ(upstream)を設定する
   * <code>-f</code> <code>--force</code> リモートリポジトリのブランチを上書きする
   #### 例
   * <code>git push origin main</code>
      * この場合ローカルリポジトリのmainブランチのコミットがリモートリポジトリであるoriginのmainブランチに送信される。
      * origin mainがorigin fooならローカルとリモートどっちもfooブランチが使われる。
      * 送信先のリポジトリへの編集権限がないと<code>fatal: unable to access 'https&#58;//github.com/uuu/rrr/': The requested URL returned error: 403</code>みたいなエラーが出てできない。
      * originの部分はURLでもいい。

<!--   * <code>git push origin</code> -->
<!--      * 今居るブランチを使ってそれに対応するoriginのブランチが更新される。 -->
<!--   * <code>git push</code> -->
<!--      * 上流ブランチとそれに対応するローカル -->

   * <code>git push origin --all</code>
      * 全てのブランチがpushされる

   * <code>git push -u origin main</code>
      * この場合はoriginのmainが上流ブランチとなる

   * <code>git push -f origin main</code>
      * リモートリポジトリのブランチがローカルのブランチと全く同じ状態になる。

   ---

</details>

<!-- ----------------------------------------------------------------------------------------------------------------------------------- -->

<br><br>

### ローカルリポジトリ関連

<details>
   <summary><code>init</code> gitディレクトリを初期化する</summary>

   ## <code>git init</code>
   #### 例
   * <code>git init</code>
      * このコマンドを実行したフォルダに.gitディレクトリを追加する。
      * gitのコマンドのほぼ全ては.gitディレクトリがないと<code>fatal: not a git repository (or any of the parent directories): .git</code>みたいなエラー吐かれて動かないのでまず最初に実行しよう。

   ---

</details>

<!-- ----------------------------------------------------------------------------------------------------------------------------------- -->
<!-- 作業の歴史からなる世界線みたいなもの。基本は1つだけど枝分かれすることがある。 -->
<br><br>
### ブランチ関連
   > <code>ブランチ</code> : 英語的には支部や枝って意味。作業の歴史からなる世界線みたいなもの。1つのコミットに紐づいている。結びついたコミットの親を辿っていくことで枝を成している。<br/>
   > ┗ 何に使うの? : リリース時に実装されるか分からない試験的な作業をするときとかメインのバージョンを崩したくないときに使う。<br/>
   > <code>上流ブランチ</code> : 別名アップストリーム(Upstream)。自分のローカルリポジトリと最新の状態を同期するための基準となるリモートブランチのこと。<br/>
   > ┗ 何に使うの? : git push や git pull を短く書きたいときとかに使う。<br/>
   > <code>リモート追跡ブランチ</code> : リモートリポジトリのブランチが示すコミットをローカルに複製したもの。リモートとローカルで比較や結合などをするときにその都度リモートリポジトリと通信するより事前に保存したリモートリポジトリの複製とやり取りする方が安全かつ高速なのでこのようなものが作られた。<br/>

<details>
   <summary><code>branch</code> ブランチの作成\名称変更\一覧</summary>

   ## <code>git branch</code>
   #### オプション等
   * <code>-M</code> 現在のブランチの名前が指定した名前へ強制的に変更される
   * <code>-b</code> 指定のブランチを削除する
   * <code>-D</code> 指定のブランチを強制的に削除する
   #### 例
   * <code>git branch</code>
      * ブランチの一覧を表示する

   * <code>git branch aaa</code>
      * 新しくaaaというブランチを作る
      * ブランチの移動はされない。

   * <code>git branch -M bbb</code>
      * aaaという名前のブランチに居る状態でやった場合aaaの名前がbbbに変更される。
      * 同名のブランチがあったらそれが上書きされるので注意。

   * <code>git branch -b bbb</code>
      * この場合bbbブランチが削除される。

   ---

</details>

<details>
   <summary><code>switch</code> ブランチの移動</summary>

   ## <code>git switch</code>
   #### オプション
   * <code>-c</code> 新しくブランチを作ってからそこに移動する
   #### 例
   * <code>git switch aaa</code>
      * aaaという名前のブランチがあればそこに移動する。なければ<code>fatal: invalid reference: aaa</code>(何かが間違っていて失敗した)というエラーが出る

   * <code>git switch -c bbb</code>
      * bbbという名前のブランチを新しく作ってからそこに移動される。
      * 既に存在しているブランチを指定している場合は<code>fatal: a branch named 'bbb' already exists</code>というエラーが出る

   ---

</details>

<details>
   <summary><code>merge</code> ブランチの結合</summary>

   ## <code>git merge</code>
   #### 例
   * <code>git merge aaa</code>
      * 現在のブランチにaaaブランチを結合する。今bbbブランチに居るならaaaブランチがbbbブランチに統合される。

   ---

</details>

<details>
   <summary><code>fetch</code> リモート追跡ブランチの更新</summary>

   ## <code>git fetch</code>
   #### 例
   * <code>git fetch origin bbb</code>
      * リモートリポジトリであるoriginのbbbブランチを使ってorigin/bbbというリモート追跡ブランチを更新する
      * originにbbbブランチがないと<code>fatal: couldn't find remote ref bbb</code>というエラーが出る

   ---

</details>

<details>
   <summary><code>pull</code> リモート追跡ブランチを最新の状態してそれを今のブランチに統合する</summary>

   ## <code>git pull</code>
   > fetchとmergeの組み合わせたのがpull。基本はmergeだが設定によってはrebaseになる場合がある。

   #### オプション
   * <code>--allow-unrelated-histories</code> ブランチが共通のコミットを持たない場合に発生する警告を無視する
   #### 例
   * <code>git pull origin aaa</code>
      * aaaという名前のリモート追跡ブランチを更新してそれを現在のブランチに結合

   * <code>git pull origin aaa --allow-unrelated-histories</code>
      * aaaという名前のリモート追跡ブランチを更新してそれを強制的に現在のブランチへ結合
      * 現在滞在してるブランチと共通のコミットを持たないブランチをpullをするとき<code>fatal: refusing to merge unrelated histories</code>という警告が出る。
         * これは関係ないリポジトリのブランチをmargeしてしまうと殆どの場合はコードベースが破壊されるため。ちなみにfatalは致命的な結果をもたらすという意味。

   ---

</details>

<!-- ----------------------------------------------------------------------------------------------------------------------------------- -->

<br><br>

### コミット関連
   > <code>ステージング(git add)</code> : 作業ディレクトリで行った変更をステージングエリアに追加するコマンド。<br/>
   > <code>ステージングエリア</code> : 次のコミットに含める変更を一時的に保存するエリア。Gitはステージングエリアにあるファイルしかコミットしてくれません。<br/>
   > <code>コミット(git commit)</code> : ステージングエリアに登録された変更をオブジェクトとして保存するコマンド<br/>
   > <code>コミットオブジェクト</code> : commitコマンドによって生成されたオブジェクト。ざっくり言うと自分のハッシュ、親のハッシュ、ステージの内容で構成されている。親は自分のコミットの前に作られたコミットのことでこれによりコミットの時系列が分かるようになっている。<br/>

<details>
   <summary><code>add</code> 作業ディレクトリで行った変更をステージングエリアに追加する</summary>

   ## <code>git add</code> 
   #### オプション
   * <code>-A</code> <code>--all</code> 全ての新規/更新/削除をステージに追加する
   * <code>-u</code> 全ての更新/削除をステージに追加する
   * <code>-p</code> 特定の変更だけを選んでステージに追加する
   > 一度もステージ、コミットしたことがないファイルが新規に該当します

   #### 例
   * <code>git add .</code>
      * 全ての新規/更新をステージに追加する

   * <code>git add text.txt</code>
      * text.txtをステージに追加する

   * <code>git add -A</code>
   * <code>git add --all</code>

   * <code>git add -u</code>

   * <code>git add -p</code>

   ---

</details>

<details>
   <summary><code>commit</code> ステージングエリアに登録された変更をブランチへ引き渡す</summary>

   ## <code>git commit</code> 
   #### オプション
   * <code>-m "[comment]"</code> コメントを指定する
   * <code>-a</code> リポジトリに登録されているファイルのステージングを自動で行う
   > <code>-m</code>をつけてコメントを一緒にしないとvimエディタが開かれてコメント書かされる(面倒くさい)からつけよう<br/>
   > <code>-a</code>は新規のファイルだとステージングしてくれないのでそのときはgit addをしないといけない。<br/>

   #### 例
   * <code>git commit -m "abcdeを変更"</code>
      * ステージングエリアに登録された変更をGitに渡す。コメントは"abcdeを変更"になる。

   * <code>git commit -a -m "abcdeを変更"</code>
      * 既に登録されたファイルのステージングをしてからコミットをする

   ---

</details>

<!-- ----------------------------------------------------------------------------------------------------------------------------------- -->

<br><br>

### 確認系

<details>
   <summary><code>status</code> ステージの状況を確認する</summary>

   ## <code>git status</code> 
   #### 例
   * <code>git status</code> 
      * ステージの状況を確認する
      * <code>Changes not staged for commit:</code>がステージにないファイル。赤色で表示される。
      * <code>Changes to be committed:</code>がステージにあるファイル。緑色で表示される。
      * <code>Untracked files:</code>は一度もステージングorコミットをしたことがないファイル。

   ---

</details>

<details>
   <summary><code>diff</code> 差分を表示する</summary>

   ## <code>git diff</code> 
   #### オプション
   * <code>--stat</code> 簡素化する
   #### 例
   * <code>git diff</code> 
      * 以前のコミットと比べて変わったファイルとその変更点を表示する

   * <code>git diff --stat</code>  
      * 以前のコミットと比べて変わったファイルを表示する

   * <code>git diff 1103304 8a6194</code> 
      * ハッシュが1103304のコミットと8a6194のコミットを比べて変わったファイルとその変更点を表示する

   * <code>git diff 1103304 8a6194 --stat</code> 
      * ハッシュが1103304のコミットと8a6194のコミットを比べて変わったファイルを表示する

   ---

</details>
<!-- ----------------------------------------------------------------------------------------------------------------------------------- -->

<br><br>

### 取り消し、復元関連

<details>
   <summary><code>restore --staged</code> git addを取り消す</summary>

   ## <code>git restore --staged</code> 
   #### 例
   * <code>git restore --staged .</code> 
      * 全てのaddを取り消す

   * <code>git restore --staged text.txt</code> 
      * text.txtのaddを取り消す
      * <code> git reset HEAD text.txt</code> でも同じことができる

   ---

</details>

<details>
   <summary><code>restore --source</code> コミットをした時のファイルの状態を復元する</summary>

   ## <code>git restore --source</code> 
   #### 例
   * <code>git restore --source c9f4fa0 text.txt</code> 
      * c9f4fa0のコミットのときのtext.txtに戻す
      * c9f4fa0はコミットハッシュ(コミットの識別番号)です。

   * <code>git restore --source c9f4fa0 .</code> 
      * 全てのファイルをc9f4fa0の状態に戻す

   ---

</details>

<br><br>

---

<br><br>

## Github外
### SSH関連
<details>
   <summary><code>ssh-keygen</code> 公開鍵と秘密鍵のペアを生成する (Windows)</summary>

   ## <code>ssh-keygen</code>
   #### オプション
   * <code>-t</code> アルゴリズムの指定
   * <code>-b</code> 鍵長の指定
   * <code>-f</code> 出力ファイル名の指定
   #### 例
   * <code>ssh-keygen -t rsa -b 4096 -m PEM -f sample.pem</code>
      * 4069の長さでrsa方式の鍵をPEM形式でsample.pemとして出力する
      * <code> ~/.ssh</code> に出力される。

   ---

</details>

---

<br><br>

## その他
<!-- ![image](https://github.com/user-attachments/assets/6d263afe-527a-49be-90c6-00aa27d7b6b9) -->
> <code>HEAD</code> : 作業中のブランチを記憶しているファイル
