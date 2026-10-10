* コマンドライン(コンソール or シェル or ターミナル)だけで全ての操作ができます
* VSCodeならCtrl+@でターミナル開くのでそこでやるといいかも
* <code>git --version</code>でバージョン出てこなかったらgitがインストールされてないのでインストールしてください
* ファイル編集するときは大体vimエディタが使われるので使い方を知りたいならこれ → [vim基本操作](https://qiita.com/iyoshi/items/af3e789a86796bc151ff)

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
      * <code>--local</code>ローカル設定を変更する
      * オプションがあるときとないときで動作は変わらない

   * <code>git config --global user.name "user"</code>
      * <code>--global </code>グローバル設定を変更する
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
   #### 例
   * <code>git clone https&#58;//github.com/uuu/rrr</code>
      * uuuさんのrrrリポジトリがこのコマンドを実行した場所に複製される。

   * <code>git clone --bare https&#58;//github.com/uuu/rrr</code>
      * <code>--bare</code> : gitディレクトリだけを複製する
      * 通常の作業には使えないのでただgitファイルが欲しいときに使う。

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

   ---

</details>

<details>
   <summary><code>remote</code> 登録されているリモートリポジトリを確認する</summary>

   ## <code>git remote</code>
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
      * <code>--all</code> : 全ブランチを対象にする

   * <code>git push -u origin main</code>
      * <code>-u</code> : 上流ブランチ(upstream)を設定する
      * この場合はoriginのmainが上流ブランチとなる

   * <code>git push -f origin main</code>
      * <code>-f</code> <code>--force </code> : リモートリポジトリのブランチを上書きする。
      * リモートリポジトリのブランチがローカルのブランチと全く同じ状態になる。

   ---

</details>

<!-- ----------------------------------------------------------------------------------------------------------------------------------- -->

<br><br>

### ローカルリポジトリ関連

<details>
   <summary><code>init</code> gitディレクトリを作成する</summary>

   ## <code>git init</code>
   #### 例
   * <code>git init</code>
      * このコマンドを実行したフォルダに.gitディレクトリを追加する。
      * gitのコマンドのほぼ全ては.gitディレクトリがないと<code>fatal: not a git repository (or any of the parent directories): .git</code>みたいなエラー吐かれて動かないのでまず最初に実行しよう。

   ---

</details>

<!-- ----------------------------------------------------------------------------------------------------------------------------------- -->

<br><br>
### ブランチ関連
   > <code>ブランチ</code> : 作業の歴史からなる世界線みたいなもの。基本は1つだけど枝分かれすることがある。<br/>
   > ┗ 何に使うの? : リリース時に実装されるか分からない試験的な作業をするときとかメインのバージョンを崩したくないときに使う。<br/>
   > <code>上流ブランチ</code> : 別名アップストリーム(Upstream)。自分のローカルリポジトリと最新の状態を同期するための基準となるリモートブランチのこと。<br/>
   > ┗ 何に使うの? : git push や git pull を短く書きたいときとかに使う。<br/>
   > <code>リモート追跡ブランチ</code> : リモートリポジトリのブランチをローカルに複製したもの。リモートとローカルで比較や結合などをするときにその都度リモートリポジトリと通信するより事前に保存したリモートリポジトリの複製とやり取りする方が安全かつ高速なのでこのようなものが作られた。<br/>

<details>
   <summary><code>branch</code> ブランチの作成\名称変更</summary>

   ## <code>git branch</code>
   #### 例
   * <code>git branch aaa</code>
      * 新しくaaaというブランチを作る
      * ブランチの移動はされない。

   * <code>git branch -M bbb</code>
      * <code>-M</code> : 現在のブランチの名前が指定した名前へ強制的に変更される。
      * aaaという名前のブランチに居る状態でやった場合aaaがbbbに変更される。
      * 同名のブランチがあったらそれが上書きされるので注意。

   * <code>git branch -b bbb</code>
      * <code>-b</code> : 指定のブランチを削除する。
      * この場合bbbブランチが削除される。

   ---

</details>

<details>
   <summary><code>switch</code> ブランチの移動</summary>

   ## <code>git switch</code>
   #### 例
   * <code>git switch aaa</code>
      * aaaという名前のブランチがあればそこに移動する。なければ<code>fatal: invalid reference: aaa</code>(何かが間違っていて失敗した)というエラーが出る

   * <code>git switch -c bbb</code> bbbという名前のブランチを新しく作ってからそこに移動される。
      * <code>-c</code> : 新しくブランチを作ってからそこに移動する。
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
      * originのbbbブランチを使ってリモートにあるorigin/bbbというリモート追跡ブランチを更新する
      * originにbbbブランチがないと<code>fatal: couldn't find remote ref bbb</code>というエラーが出る

   ---

</details>

<details>
   <summary><code>pull</code> リモートリ追跡ブランチを最新の状態してそれを今のブランチに統合する</summary>

   ## <code>git pull</code>
   > fetchとmergeの組み合わせたのがpull。基本はmergeだが設定によってはrebaseになる場合がある。

   #### 例
   * <code>git pull origin aaa</code>
      * aaaという名前のリモート追跡ブランチを更新してそれを現在のブランチに結合

   * <code>git pull origin aaa --allow-unrelated-histories</code>
      * <code>--allow-unrelated-histories</code> : ブランチが共通のコミットを持たない場合に発生する警告を無視する
      * aaaという名前のリモート追跡ブランチを更新してそれを強制的に現在のブランチへ結合
      * 現在滞在してるブランチと共通のコミットを持たないブランチをpullをするとき<code>fatal: refusing to merge unrelated histories</code>という警告が出る。
         * これは関係ないリポジトリのブランチをmargeしてしまうとコードベースの破壊されるため。ちなみにfatalは致命的な結果をもたらすという意味。

   ---

</details>

<!-- ----------------------------------------------------------------------------------------------------------------------------------- -->

<br><br>

### コミット関連
   > <code>ステージング(git add)</code> : 作業ディレクトリで行った変更をステージングエリアに登録するコマンド。<br/>
   > <code>ステージングエリア</code> : 次のコミットに含める変更を一時的に保存するエリア。Gitはステージングエリアにあるファイルしかコミットしてくれません。<br/>
   > <code>コミット(git commit)</code> : 英語的には引き渡すって意味。その意味の通り、ステージングエリアに登録された変更を束ねてブランチへ引き渡すコマンド<br/>

<details>
   <summary><code>add</code> 作業ディレクトリで行った変更をステージングエリアに登録する</summary>

   ## <code>git add</code> 
   #### 例
   * <code>git add .</code>
      * 全ての変更をステージに登録する

   * <code>git add text.txt</code>
      * text.txtの変更をステージに登録加する

   ---

</details>

<details>
   <summary><code>commit</code> ステージングエリアに登録された変更をブランチへ引き渡す</summary>

   ## <code>git add</code> 
   > <code>-m</code>オプションつけてコメントを一緒にしないとvimエディタが開かれてコメント書かされる(面倒くさい)からつけよう<br/>
   > <code>-a</code>オプションを付けるとリポジトリに登録されているファイルのステージングを自動でやってくれる。新規のファイルはリポジトリに登録されていないのでgit addをしないとコミットできない。<br/>

   #### 例
   * <code>git commit -m "abcdeを変更"</code>
      * ステージングエリアに登録された変更をGitに渡す。コメントは"abcdeを変更"になる。

   * <code>git commit -a -m "abcdeを変更"</code>
      * 既に登録されたファイルのステージングをしてからコミットをする

   ---

</details>

<!-- ----------------------------------------------------------------------------------------------------------------------------------- -->

<br><br>

### 取り消し、復元関連

<details>
   <summary><code>restore --staged</code> git addを取り消す</summary>

   ## <code>git restore --staged</code> 
   #### 例
   * <code>git restore --staged</code> 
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

   ---

</details>

---

![image](https://github.com/user-attachments/assets/6d263afe-527a-49be-90c6-00aa27d7b6b9)
> <code>HEAD</code> : 作業中のブランチを記憶しているファイル
