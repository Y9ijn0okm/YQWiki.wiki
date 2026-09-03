* Gitに一度も触ったことがない人向けの記事です
* **Windowsでの操作を前提としています**
* Gitはコマンドライン(コンソール or シェル or ターミナル)だけで全ての操作ができます
* Gitのコマンドについて詳しく知りたい場合は[こっち](https://github.com/Y9ijn0okm/YQWiki/wiki/%E3%80%90Git%E3%80%91%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E4%B8%80%E8%A6%A7%E3%81%A8%E8%AA%AC%E6%98%8E)を見てください
* [コマンド一覧と説明](https://github.com/Y9ijn0okm/YQWiki/wiki/%E3%80%90Git%E3%80%91%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E4%B8%80%E8%A6%A7%E3%81%A8%E8%AA%AC%E6%98%8E)の上にある[単語の意味]を記憶しておいた方が理解がしやすいと思います

<!-- -------------------------------------------------------------------------------------------------------------------------- -->


## Gitのダウンロード
<details>
<summary>折りたたみ</summary>

<details>
   <summary>【1】Gitのダウンロード</summary>
<table><td>

## 1. Gitが既にダウンロードされていないか確認する
- コマンドができるよって人はgit -vでバージョン出るか確認してください。
1. コマンドができない人はWindowsマークのキーを押して出てきたやつの一番上側にアプリ、設定、ドキュメントの検索ってのがあると思うのでそこにgitと入力、
2. 青赤緑黄色のアイコンでGit BachかGit GUI、Git CMDと書かれたものが出てきたらGitのダウンロードは不必要です。出てこなかったらダウンロードは必須です。
- Gitをダウンロードしたのがかなり昔かもって人はバージョンが古いせいでここと話がかみ合わないしれないのでダウンロード(更新)した方がいいかも
   - ちなみに編集者は2.55.0を使ってます。

## 2. Gitのサイトからインストーラーをダウンロードする
- ここからダウンロードできる[[https://git-scm.com/install/windows]]
![image](https://github.com/user-attachments/assets/c840636e-7fc6-488e-a0af-edf8e3456318)
- [Click here to download]ってやつをクリックするとダウンロードできる

## 3. インストーラーを開く
- これを開く<br>![image](https://github.com/user-attachments/assets/b6a4641e-f169-4663-93c2-707e648b1154)

- 特にこだわりがないならnextを連打するだけでいい<br>![image](https://github.com/user-attachments/assets/8b6adf84-86a0-41d8-835c-a7f24f2138ba)

</td></table>
</details>

</details>

<!-- -------------------------------------------------------------------------------------------------------------------------- -->
<!-- -------------------------------------------------------------------------------------------------------------------------- -->
<!-- -------------------------------------------------------------------------------------------------------------------------- -->


<br>

## 【チュートリアルその1】リポジトリを作成してそれをGithubにコピーする
<details>
   <summary>折りたたみ</summary>
   <table><td>


   ![image](https://github.com/user-attachments/assets/9a317fc7-77e3-4b19-b0dc-9c4728779807)<br></td></table>
   > これを丁寧に説明しているだけ<br>
   > LinuxでDocker使ってサーバー建てたりしてるんだけど～って人はこれだけでも分かる


**いきなり本物のプログラムでやると後悔するかもしれないので新しくフォルダとテキストファイルを作ってそこでやりましょう。**<br>
CLIに慣れてる人は【2】から始められます

<br>

<details>
<summary>【1】ファイルやウィンドウの準備</summary>

<table><td>

## 1. 新しくフォルダとファイルを作る
#### つくりかた
1. 
   <details>
   <summary>特に何も言う事はない</summary>

   > 出来たらこんな感じのウィンドウが開かれているはず
   > ![20260829010712](https://github.com/user-attachments/assets/fc839d74-a13e-4c5c-ad36-6420228125cb)
   </details>

<br>

## 2. シェルを開く
#### 開き方
1. 
   タスクバーにあるWindowsマークを<code>右クリック</code> → <code>ターミナル</code>を選ぶ<br>
   > ![20260828212610](https://github.com/user-attachments/assets/6f48c7e9-ffa8-4158-8ffa-04e26cf7e156)<br>

2. シェルが開く
   > ![20260828191636](https://github.com/user-attachments/assets/9ebf13f5-0df6-4d4a-9a12-b2c46287be44)<br>

<br>

## 3. シェルプロセスの作業ディレクトリ（カレントディレクトリ）をプログラムがあるディレクトリに変更する
- 
   <details>
   <summary>どういうこと？</summary>

   > こういうこと<br>
   > ![20260828204353](https://github.com/user-attachments/assets/22eb018e-c8b5-4be7-bc3a-7529875d4988)<br>

   > エクスプローラーの方はC:とUsersが省略されてますね。<br>

   > 当たり前だけど<code>C:\Users\Y9ijn0okm\source\repos\GitTutorial</code>のところとかは人によって違います。<br>
   </details>

#### やり方
1. 
   プログラムがあるディレクトリのアドレスをコピー<br>
   > ![20260828184034](https://github.com/user-attachments/assets/d5a3e621-ac49-47a5-ac0a-995894c33ace)<br>
   > アドレスのところで右クリックするとコピーができる<br>

2. 
   <code> 1. シェルを開く </code>で開いたシェルに<code>cd </code>を入力、その後ろにコピーしたアドレスを張り付けて<code>Enterキー</code>を押します<br>
   > <code> 1. シェルを開く </code>で開いたシェル<br>
   > ![20260828191636](https://github.com/user-attachments/assets/9ebf13f5-0df6-4d4a-9a12-b2c46287be44)<br>
   > <code>cd </code>を入力、その後ろにコピーしたアドレスを張り付けて<code>Enterキー</code>を押す<br>
   > ![20260828191650](https://github.com/user-attachments/assets/ec0b06b8-3610-4dbf-a59c-0ac0d537a87d)

   > コピーは<code>CtrlキーとVキー同時押し</code>はもちろん<code>右クリック</code>でもできます<br>
   > cdとアドレスの間のスペースを忘れずに！<br>

   > アドレスの途中にスペースが含まれているとスペースのところでアドレスが終わってしまい正しいアドレスではなくなってしまうのでそのときはアドレスの両端に<code>"</code>を付けてください<br>

   > ちなみにアドレスをコピーしなくてもエクスプローラーからディレクトリをシェルにドラッグ&ドロップすることでパスを張り付けることができます
   </details>

<br>

## 【別のやり方】エクスプローラーからシェルを開く
* シェルを開く、シェルの作業ディレクトリをプログラムがあるディレクトリに変更する、が一緒になったやり方
#### やり方
1. 
   <details>
   <summary>プログラムがあるディレクトリで<code>右クリック</code></summary>

   > ![20260828181216](https://github.com/user-attachments/assets/0433378f-92f8-4eb0-8c87-8233d2e39df3)
   </details>

2. 
   <details>
   <summary><code>ターミナルで開く</code>を押すと作業ディレクトリがターミナルを開いたディレクトリになった状態でPowerShellが出てくる</summary>

   > ![20260828181644](https://github.com/user-attachments/assets/3f9892ed-1cc5-4afc-a8de-678774d3c3e8)
   </details>

<br>

</td></table>

</details>

<!-- -------------------------------------------------------------------------------------------------------------------------- -->

<details>
   <summary>【2】Gitで使うユーザー名とメールアドレスの設定をする</summary>

<table><td>

## 1. Gitで使うメールアドレスとユーザー名の設定
#### やり方
1. シェルに<code>git config --global user.email "you@example.com"</code>と<code>git config --global user.name "Your Name"</code>を入力<br>
   <code>you@example.com</code>と<code>Your Name</code>のところは自分の好きなように変えてください。
   > ![image](https://github.com/user-attachments/assets/642f7993-06cf-4cd0-8e2f-05eabc13e8f2)
   > この2つはGitがコミットの際とかに使うもので、Githubのアカウントはあんまり関係ないです。<br>

   > メール認証や本人確認は一切ないので他人になりすますことも...<br>

   > <table><td>

   ![image](https://github.com/user-attachments/assets/9ff6fb8d-a39e-4655-ab5b-1c975bbd71e8)
   </td></table>
   コミットした人を記録する際にこれらが使用されたと分かりますね

<br>

</td></table>
</details>

<!-- -------------------------------------------------------------------------------------------------------------------------- -->


<details>
   <summary>【3】リポジトリの用意</summary>

<table><td>

## 1. gitディレクトリを作成
<code>リポジトリ</code> : プロジェクトの全てが詰まったフォルダみたいなもの。主にgitディレクトリとソースコードを含んでいる。<br>
<code>gitディレクトリ</code> : Gitのデータが入っているディレクトリのこと。変更履歴やブランチ、タグなどの情報が含まれている。

#### 作り方
1. 
   シェルに<code>git init</code>と入力<br>
   > ![20260828215034](https://github.com/user-attachments/assets/076fdb47-1742-49bb-9952-f0188c7ebb21)<br>
   > <code>Initialized empty Git repository in :</code>が表示されていれば大丈夫

2. 
   隠しフォルダを表示する設定に変更する<br>
   > エクスプローラーでアドレスの下にある<code>表示</code> → <code>表示</code>を順にクリックすると<code>隠しファイル</code>が出てくる。チェックが付いていなければそれもクリックすると<code>.git</code>が見えるようになる<br>
   > ![image](https://github.com/user-attachments/assets/a305e49f-bbd9-4dc6-8c9b-b938bb32fbda)<br>
   > ついでに、**ファイル名拡張子**も有効じゃなければ有効にしておこう。<br>
   > チェックがついているのに見えないときは<code>Initialized empty Git repository in :</code>の後ろに続くアドレスとエクスプローラーで表示されているアドレスが同じか確認しよう。

3. 
   gitディレクトリがあることを確認
   > ![20260828215650](https://github.com/user-attachments/assets/c9413597-9e4b-4313-92b8-564860133147)

<br>

## 2. リポジトリに変更記録を追加する
今のままだとGitのデータが何もない状態。これだとリポジトリとして機能していないので変更記録を追加しましょう。<br>
<code>ステージング(git add)</code> : 作業ディレクトリで行った変更をステージングエリアに登録するコマンド。<br>
<code>ステージングエリア</code> : 次のコミットに含める変更を一時的に保存するエリア。Gitはステージングエリアにあるファイルしかコミットしてくれません。<br>
<code>コミット(git commit)</code> : 英語的には引き渡すって意味。その意味の通り、ステージングエリアに登録された変更をGitのデータベースへ引き渡す役割を持っている<br>
GitのデータベースはGitディレクトリのことだと思ってください。

#### やり方
1. 
   <code>git add .</code>でステージングエリアに編集内容を登録する

   > ![20260828234843](https://github.com/user-attachments/assets/9068df4e-278e-48e7-a819-f5d505d0fd12)
   > 成功すると特に何も表示されない

   > addの後ろの<code>.</code>は全てのファイルを意味しています。これを特定のファイルの名前とかに変えればそれだけをステージングエリアに追加できます。

2. 
   <code>git commit</code>でステージングエリアに登録された変更をGitのデータベースへ引き渡す
   > ![20260828235114](https://github.com/user-attachments/assets/d0c768d4-252c-44ff-85d3-5133f8d8d5c4)
   > <code>-m</code>のオプションをつけてコミットの内容も一緒に記述しないとvimエディタで書かされるので付けよう。<br>
   > <code>first commit</code>のところはコミットの内容を描くところです。好きな内容に変えても大丈夫です。

<details>
   <summary>全部上手く行けばシェルがこんな感じになる</summary>

   ![20260828233307](https://github.com/user-attachments/assets/3fc2f7fe-d51c-430d-946c-f2453504a131)
</details>

<br>

##  3. ブランチの名前を変える
初期のブランチ名はmasterですが、最近はそれが単語の意味的によろしくないとされているので変えます。

#### やり方
1. <code>git branch</code>で現在のブランチの一覧が出ます。
2. <code>* master</code>と表示されたら<code>git branch -M main</code>でブランチの名前をmasterからmainに変更しましょう。
3. もう一度<code>git branch</code>とすると変更を確認できます。<br>
![image](https://github.com/user-attachments/assets/501938cc-0548-4b06-ad17-6c6b14e9ef74)

<br>


</td></table>

</details>

<!-- -------------------------------------------------------------------------------------------------------------------------- -->

<details>
   <summary>【4】リモートリポジトリを作ってそれにローカルリポジトリをコピーする</summary>

<table><td>

## 1. リモートリポジトリを作成する
- 
   <details>
   <summary>どれのこと？</summary>

   > これのこと<br>
   > ![image](https://github.com/user-attachments/assets/d0118c77-d318-44a9-adac-a1bd1d9804af)
   </details>

#### やり方
1. [[https://github.com/]]にログインする
2. 右上の+ボタンから<code>New repository</code>を選択、または[[https://github.com/new]]に移動
3. 
   <details>
      <summary>リポジトリの設定を好きなようにしたらリポジトリを作成する</summary>

      ![image](https://github.com/user-attachments/assets/cffc18fd-13c9-4016-affe-6969f8cbe221)

      全部後で変更可能なので適当にやってもいい。<code>Create repository</code>を押すと空のリモートリポジトリが出来上がる。
   </details>

<br>

## 2. ローカルリポジトリとリモートリポジトリを結合

#### やり方
1. <code>git remote add </code>でローカルリポジトリが使用するリモートリポジトリの枠へリモートリポジトリを追加する
   > ![image](https://github.com/user-attachments/assets/a669ca31-e8b6-466e-96e2-248fe9eaf559)

   > <code>origin</code>のところは好きなようにして大丈夫ですけどメジャーなのはoriginです。<br>
   > URLはさっき作ったリモートリポジトリのものにしてください。

2. <code>git push -u origin master</code>でローカルリポジトリをリモートリポジトリに転送する
   > ![20260830153647](https://github.com/user-attachments/assets/5b3f510a-15ce-4305-b496-11e3785e8254)

   <details>
   <summary>GitとGithubの連携がされていないとGit Credential Managerが出てきて連携をさせられます</summary>

   > 頑張ってこの画面にしよう<br>
   > ![image](https://github.com/user-attachments/assets/c79c5f28-4d50-4f1c-bdd5-bf1fd3008a50)
   </details>
   
<br>

## 3. Githubを確認する
確認できたら【チュートリアルその1】は終わりです

<br>

</td></table>

</details>


<!-- -------------------------------------------------------------------------------------------------------------------------- -->


<details>
   <summary>【番外編】リポジトリを公開/非公開にする、削除する</summary>

<table><td>

## 1. リモートリポジトリを削除する
<details>
   <summary>やり方</summary>

1. 
   消したいリモートリポジトリのページ上部にある<code>Settings</code>を選択
   > ![image](https://github.com/user-attachments/assets/e10ab5ed-7353-472c-b0ea-7948514527af)

   ---
   > ![image](https://github.com/user-attachments/assets/59fde8de-db9d-49b4-89a3-947a45df2b32)

2. 
   左側のメニューの<code>General</code>を選択して、そのページの一番下側にある<code>Danger Zone</code>の<code>Delete this repository</code>を選択
   > ![image](https://github.com/user-attachments/assets/888f43ab-f662-4bfe-acc7-01e4a08f3aa0)

3. 
   <code>I want to delete this repository</code> → <code>I have read and understand there effects</code>を押して、最後に自分のユーザー名/リポジトリ名を記入して<code>Delete this repository</code>を押したら削除できる。
   > ![image](https://github.com/user-attachments/assets/567c6e5e-49cd-4f06-9f7f-4b80194ac1d8)<br>
   > 最後に本人確認が行われることがあります。

</details>

<br>

## 2. リモートリポジトリを公開/非公開にする
<details>
   <summary>やり方</summary>

1. <code>1. リモートリポジトリを削除する</code>で訪れた<code>Danger Zone</code>に<code>Change visibility</code>があるのでそれを選択
   > ![image](https://github.com/user-attachments/assets/4e296b5c-0f0f-4458-8d53-7d94a1db62f0)

2. 
   説明を読んでボタンをポチポチしていくと<code>Make this repository private</code>が出てくるのでそれを押したら可視性が変わる。
   > 最後に本人確認が行われることがあります。

</details>


<br>

## 3. ローカルリポジトリを削除する
#### やり方
1.
   .gitディレクトリを削除すれば編集記録等のデータが削除できます


<br>

</td></table>

</details>

</details>
<!-- -------------------------------------------------------------------------------------------------------------------------- -->
<!-- -------------------------------------------------------------------------------------------------------------------------- -->
<!-- -------------------------------------------------------------------------------------------------------------------------- -->

