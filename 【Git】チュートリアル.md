* Gitに一度も触ったことがない人向けの記事です
* **Windowsでの操作を前提としています**
* Gitはコマンドライン(コンソール or シェル or ターミナル)だけで全ての操作ができます
* Gitのコマンドについて詳しく知りたい場合は[こっち](https://github.com/Y9ijn0okm/YQWiki/wiki/%E3%80%90Git%E3%80%91%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E4%B8%80%E8%A6%A7%E3%81%A8%E8%AA%AC%E6%98%8E)を見てください
* [コマンド一覧と説明](https://github.com/Y9ijn0okm/YQWiki/wiki/%E3%80%90Git%E3%80%91%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E4%B8%80%E8%A6%A7%E3%81%A8%E8%AA%AC%E6%98%8E)の上にある[単語の意味]を記憶しておいた方が理解がしやすいと思います

<details>
<summary>これクリックできます</summary>
もう一度クリックすると非表示になります
</details>

## Gitをダウンロードしよう
もうやってあるなら飛ばしていいよ

<details>
   <summary>【1】Gitのダウンロード</summary>
<table><td>

## 1. Gitのサイトからインストーラーをダウンロードする
- ここからダウンロードできる[[https://git-scm.com/install/windows]]
![image](https://github.com/user-attachments/assets/c840636e-7fc6-488e-a0af-edf8e3456318)
- [Click here to download]ってやつをクリックするとダウンロードできる

## 2. インストーラーを開く
- これを開く<br>![image](https://github.com/user-attachments/assets/b6a4641e-f169-4663-93c2-707e648b1154)

- 特にこだわりがないならnextを連打するだけでいい<br>![image](https://github.com/user-attachments/assets/8b6adf84-86a0-41d8-835c-a7f24f2138ba)

</td></table>
</details>


## 【チュートリアルその1】プログラムにリポジトリを追加してそれをGithubにコピーする
コピーしたいプログラムがなければ適当な場所にフォルダとテキストファイルを作ってそれを代わりにしてやってください

<br>

<details>
   <summary>【1】ウィンドウの準備</summary>

<table><td>

## 1. エクスプローラーを開く
- プログラムがある場所を開いてください<br>私はこのフォルダを使ってチュートリアルをやります<br>![20260829010712](https://github.com/user-attachments/assets/fc839d74-a13e-4c5c-ad36-6420228125cb)
#### やり方
1. エクスプローラーを開く
   > エクスプローラーのアイコンはこれ → ![image](https://github.com/user-attachments/assets/cc25a8a9-a7a3-40c8-8a5a-a8f093b0eb66)
2. プログラムがある場所まで移動する
   > 意味がわかんないっぴって人は...もうちょっとパソコンに慣れてからまたここに来よう。

<br>
</td></table>

<table><td>

## 2. シェルを開く
- このウィンドウを出したい<br>![20260828191636](https://github.com/user-attachments/assets/9ebf13f5-0df6-4d4a-9a12-b2c46287be44)

#### 開き方
1. 
   <details open>
   <summary>タスクバーにあるWindowsマークを<code>右クリック</code> → <code>ターミナル</code>を選ぶ</summary>

   ![20260828212610](https://github.com/user-attachments/assets/6f48c7e9-ffa8-4158-8ffa-04e26cf7e156)
   </details>

</td></table>

<br>
<table><td>

## 3. シェルプロセスの作業ディレクトリ（カレントディレクトリ）をプログラムがあるディレクトリに変更する
- シェルの作業ディレクトリとプログラムのディレクトリを一緒にしたい<br>![20260828204353](https://github.com/user-attachments/assets/22eb018e-c8b5-4be7-bc3a-7529875d4988)
   > エクスプローラーの方はC:とUsersが省略されてますね。

   > <code>C:\Users\Y9ijn0okm\source\repos\GitTutorial</code>のところとかは人によって違います。

#### やり方
1. 
   <details open>
   <summary>プログラムがあるディレクトリのアドレスをコピー</summary>
   アドレスのところで右クリックするとコピーができる<br>

   ![20260828184034](https://github.com/user-attachments/assets/d5a3e621-ac49-47a5-ac0a-995894c33ace)
   </details>

2. 
   <details open>
   <summary>シェルの作業ディレクトリを変更する</summary>
   <code>1. シェルを開くで</code>開いたシェルに<code>cd </code>を入力、その後ろにコピーしたアドレスを張り付けて<code>Enterキー</code>を押します<br>

   ![20260828191636](https://github.com/user-attachments/assets/9ebf13f5-0df6-4d4a-9a12-b2c46287be44)
   ![20260828191650](https://github.com/user-attachments/assets/ec0b06b8-3610-4dbf-a59c-0ac0d537a87d)

   > コピーは<code>CtrlキーとVキー同時押し</code>はもちろん<code>右クリック</code>でもできます<br>
   > cdとアドレスの間のスペースを忘れずに！<br>

   > アドレスの途中にスペースが含まれているとスペースのところでアドレスが終わってしまい正しいアドレスではなくなってしまうのでそのときはアドレスの両端に<code>"</code>を付けてください<br>

   > ちなみにアドレスをコピーしなくてもエクスプローラーからディレクトリをシェルにドラッグ&ドロップすることでパスを張り付けることができます
   </details>

</td></table>

<br>
<table><td>

## 【別のやり方】エクスプローラーからシェルを開く
* シェルを開く、シェルの作業ディレクトリをプログラムがあるディレクトリに変更する、が一緒になったやり方
1. プログラムがあるディレクトリで<code>右クリック</code> → <code>ターミナルで開く</code>
   <details>
   <summary>プログラムがあるディレクトリで<code>右クリック</code></summary>

   ![20260828181216](https://github.com/user-attachments/assets/0433378f-92f8-4eb0-8c87-8233d2e39df3)
   </details>

   <details>
   <summary><code>ターミナルで開く</code>を押すと作業ディレクトリがターミナルを開いたディレクトリになった状態でPowerShellが出てくる</summary>

   ![20260828181644](https://github.com/user-attachments/assets/3f9892ed-1cc5-4afc-a8de-678774d3c3e8)
   </details>

</td></table>

</details>





<details>
   <summary>【2】リポジトリの用意</summary>

<table><td>

## 1. gitディレクトリを作成
- gitディレクトリは<code>.git</code>という名前の隠しフォルダだよ<br>![20260828215650](https://github.com/user-attachments/assets/c9413597-9e4b-4313-92b8-564860133147)

#### 作り方
1. 
   <details>
      <summary>シェルに<code>git init</code>と入力</summary>

      ![20260828215034](https://github.com/user-attachments/assets/076fdb47-1742-49bb-9952-f0188c7ebb21)

      <code>Initialized empty Git repository in :</code>が表示されていれば大丈夫
   </details>

<code>Initialized empty Git repository in :</code>と表示されたのに<code>.git</code>フォルダが見つからないとき

1. 
   <details>
      <summary>隠しフォルダを表示する設定に変更する</summary>

      - エクスプローラーでアドレスの下にある<code>表示</code> → <code>表示</code>を順にクリックすると<code>隠しファイル</code>が出てくる。チェックが付いていなければそれもクリックすると<code>.git</code>が見えるようになる<br>

      ![image](https://github.com/user-attachments/assets/a305e49f-bbd9-4dc6-8c9b-b938bb32fbda)

      > ついでにファイル名拡張子も有効にしておこう。

      > チェックがついているのに見えないときは<code>Initialized empty Git repository in :</code>の後ろに続くアドレスとエクスプローラーで表示されているアドレスが同じか確認しよう。

   </details>

</td></table>

<br>
<table><td>

## 2. リポジトリにファイルを登録する
- 全部上手く行けばシェルがこんな感じになる<br>![20260828233307](https://github.com/user-attachments/assets/3fc2f7fe-d51c-430d-946c-f2453504a131)

#### やり方
1.
   <details>
      <summary>Gitで管理したくないファイルを指定する</summary>

      - 外部から入手したパッケージやモジュール、公開してはいけないトークン等が入っているフォルダ又はファイルを無視リストに登録します。
      - 管理したくないファイルがなければここは飛ばして大丈夫です。
      - <code>.gitignore</code>というファイルを作ってください。<br>
      ![20260829082844](https://github.com/user-attachments/assets/8f06523e-4f5f-4fdc-a583-67fc08111170)
      ![image](https://github.com/user-attachments/assets/d94b7034-e72c-4e97-a293-bd32cb385f10)
      ![20260829082908](https://github.com/user-attachments/assets/ad0815c1-e438-4255-95e7-ee26dacb41d7)
      > <code>拡張子を変更すると、ファイルが使えなくなる可能性があります。変更しますか？</code>という警告が出ますがこれは<code>はい</code>を選んでも大丈夫です。
      - 作ったらそれをテキストエディタやVSCodeなどで開いて管理したくないファイルの名前を書きましょう 例 : <br>
      ![20260829083813](https://github.com/user-attachments/assets/cdfa6354-3794-491d-b4fd-8ed0e741f4a5)
      > <code>Ctrlキー + Sキー</code>で保存ができます。

   </details>

2. 
   <details>
      <summary><code>git add .</code>でコミット予定のステージにファイルを追加する</summary>

      ![20260828234843](https://github.com/user-attachments/assets/9068df4e-278e-48e7-a819-f5d505d0fd12)

      > 成功すると特に何も表示されない

      > <code>.</code>は全てのファイルを意味しています。
   </details>

2. 
   <details>
      <summary><code>git commit</code>でファイルの追加を記録する</summary>

      ![20260828235114](https://github.com/user-attachments/assets/d0c768d4-252c-44ff-85d3-5133f8d8d5c4)

      > <code>-m</code>のオプションをつけてコミットの内容も一緒に記述しないとvimエディタで書かされるので付けよう。<br>
      > <code>first commit</code>のところは好きな内容に変えても大丈夫です。

   </details>

</td></table>

<table><td>

##  ブランチの名前を変える
- 初期のブランチ名はmasterですが、最近はそれが単語の意味的によろしくないとされています。<br>![image](https://github.com/user-attachments/assets/501938cc-0548-4b06-ad17-6c6b14e9ef74)

#### やり方
1. <code>git branch</code>で現在のブランチの一覧が出ます。
2. <code>* master</code>と表示されたら<code>git branch -M main</code>でブランチの名前をmasterからmainに変更しましょう。
3. もう一度<code>git branch</code>とすると変更を確認できます。<br>

</td></table>

</details>





<details>
   <summary>【3】リモートリポジトリを作ってそれにローカルリポジトリをコピーする</summary>

<table><td>

## 1. リモートリポジトリを作成する
![image](https://github.com/user-attachments/assets/d0118c77-d318-44a9-adac-a1bd1d9804af)

#### やり方
1. [[https://github.com/]]にログインする
2. 右上の+ボタンから<code>New repository</code>を選択、または[[https://github.com/new]]にアクセス
3. 
   <details>
      <summary>リポジトリの設定を好きなようにしたらリポジトリを作成する</summary>

      ![image](https://github.com/user-attachments/assets/cffc18fd-13c9-4016-affe-6969f8cbe221)

      全部後で変更可能なので適当にやってもいい。<code>Create repository</code>を押すと空のリモートリポジトリが出来上がる。
   </details>

</td></table>

<table><td>

## 2. リモートリポジトリへローカルリポジトリをコピーする

#### やり方
1. <code>git remote add </code>でローカルリポジトリが使用するリモートリポジトリの枠へリモートリポジトリを追加する
   <code>origin</code>のところは好きなようにして大丈夫ですけどメジャーなのはoriginです。
   URLはさっき作ったリモートリポジトリのものにしてください。
2. <code>git push -u origin master</code>

</td></table>

</details>
