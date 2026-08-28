* Gitに一度も触ったことがない人向けの記事です
* Windowsでの操作を前提としています
* Gitはコマンドライン(コンソール or シェル or ターミナル)だけで全ての操作ができます

<details>
<summary>これクリックできます</summary>
もう一度クリックすると非表示になります
</details>

## 【チュートリアルその1】プログラムにリポジトリを追加してそれをGithubにコピーする
コピーしたいプログラムがなければテキストファイルを作ってそれを代わりにしてやってください

<br>

<details>
   <summary>【1】ウィンドウの準備</summary>

<table><td>

## 1. エクスプローラーを開く
- これいる？
- プログラムがある場所を開いてください<br>例 : <img width="1224" height="607" alt="20260829010712" src="https://github.com/user-attachments/assets/fc839d74-a13e-4c5c-ad36-6420228125cb" />
#### やり方
1. エクスプローラーを開く
   > エクスプローラーのアイコンはこれ → <img width="35" height="32" alt="image" src="https://github.com/user-attachments/assets/cc25a8a9-a7a3-40c8-8a5a-a8f093b0eb66" />
2. プログラムがある場所まで移動する
   > 意味がわかんないっぴって人は...もうちょっとパソコンに慣れてからまたここに来よう。

<br>
</td></table>

<table><td>

## 2. シェルを開く
- このウィンドウを出したい<br><img width="1127" height="211" alt="20260828191636" src="https://github.com/user-attachments/assets/9ebf13f5-0df6-4d4a-9a12-b2c46287be44" />

#### 開き方
1. 
   <details open>
   <summary>タスクバーにあるWindowsマークを<code>右クリック</code> → <code>ターミナル</code>を選ぶ</summary>
   <img width="259" height="627" alt="20260828212610" src="https://github.com/user-attachments/assets/6f48c7e9-ffa8-4158-8ffa-04e26cf7e156" />
   </details>

</td></table>

<br>
<table><td>

## 3. シェルプロセスの作業ディレクトリ（カレントディレクトリ）をプログラムがあるディレクトリに変更する
- シェルの作業ディレクトリとプログラムのディレクトリを一緒にしたい<br><img width="1138" height="300" alt="20260828204353" src="https://github.com/user-attachments/assets/22eb018e-c8b5-4be7-bc3a-7529875d4988" />
   > エクスプローラーの方はC:とUsersが省略されてますね<br>

#### やり方
1. 
   <details open>
   <summary>プログラムがあるディレクトリのアドレスをコピー</summary>
   アドレスのところで右クリックするとコピーができる<br>
   <img width="1224" height="227" alt="20260828184034" src="https://github.com/user-attachments/assets/d5a3e621-ac49-47a5-ac0a-995894c33ace" />
   </details>

2. 
   <details open>
   <summary>シェルの作業ディレクトリを変更する</summary>
   <code>1. シェルを開くで</code>開いたシェルに<code>cd </code>を入力、その後ろにコピーしたアドレスを張り付けて<code>Enterキー</code>を押します<br>
   <img width="1127" height="211" alt="20260828191636" src="https://github.com/user-attachments/assets/9ebf13f5-0df6-4d4a-9a12-b2c46287be44" /><br>
   <img width="1127" height="211" alt="20260828191650" src="https://github.com/user-attachments/assets/ec0b06b8-3610-4dbf-a59c-0ac0d537a87d" />

   > コピーは<code>CtrlキーとVキー同時押し</code>はもちろん<code>右クリック</code>でもできます<br>
   > cdとアドレスの間のスペースを忘れずに！<br>

   > アドレスの中にスペースが含まれていたりすると<code>"</code>がアドレスの両端に付きます<br>
   > <code>"</code>を消すとスペースの部分でアドレスが終わってしまい正しいアドレスではなくなってしまうので消さないでください

   > アドレスをコピーしなくてもエクスプローラーからディレクトリをシェルにドラッグ&ドロップすることでもパスを張り付けることができます
   </details>

</td></table>

<br>
<table><td>

## 【別のやり方】エクスプローラーからシェルを開く
* シェルを開く、シェルの作業ディレクトリをプログラムがあるディレクトリに変更する、が一緒になったやり方
1. プログラムがあるディレクトリで<code>右クリック</code> → <code>ターミナルで開く</code>
   <details>
   <summary>プログラムがあるディレクトリで<code>右クリック</code></summary>
   <img width="1224" height="607" alt="20260828181216" src="https://github.com/user-attachments/assets/0433378f-92f8-4eb0-8c87-8233d2e39df3" />
   </details>

   <details>
   <summary><code>ターミナルで開く</code>を押すと作業ディレクトリがターミナルを開いたディレクトリになった状態でPowerShellが出てくる</summary>
   <img width="1224" height="607" alt="20260828181216" src="https://github.com/user-attachments/assets/db251656-b67e-43b8-9b42-473628d88271" />
   </details>

</td></table>

</details>





<details>
   <summary>【2】リポジトリの用意</summary>

<table><td>

## 1. gitディレクトリを作成
- gitディレクトリは<code>.git</code>という名前の隠しフォルダだよ<br><img width="1224" height="264" alt="20260828215650" src="https://github.com/user-attachments/assets/c9413597-9e4b-4313-92b8-564860133147" />

#### 作り方
1. 
   <details>
      <summary>シェルに<code>git init</code>と入力</summary>
      <img width="1127" height="211" alt="20260828215034" src="https://github.com/user-attachments/assets/076fdb47-1742-49bb-9952-f0188c7ebb21" />

      <code>Initialized empty Git repository in :</code>が表示されていれば大丈夫
   </details>

<code>Initialized empty Git repository in :</code>と表示されたのに<code>.git</code>フォルダが見つからないとき

1. 
   <details>
      <summary>隠しフォルダを表示する設定に変更する</summary>

      - エクスプローラーでアドレスの下にある<code>表示</code> → <code>表示</code>を順にクリックすると<code>隠しファイル</code>が出てくる。チェックが付いていなければそれもクリックすると<code>.git</code>が見えるようになる<br>
      <img width="486" height="580" alt="image" src="https://github.com/user-attachments/assets/a305e49f-bbd9-4dc6-8c9b-b938bb32fbda" />


      > チェックがついているのに見えないときは<code>Initialized empty Git repository in :</code>の後ろに続くアドレスとエクスプローラーで表示されているアドレスが同じか確認しよう。

   </details>

</td></table>

<br>
<table><td>

## 2. リポジトリにファイルを登録する
- 全部上手く行けばシェルがこんな感じになる<br><img width="1126" height="318" alt="20260828233307" src="https://github.com/user-attachments/assets/4ce13c65-bf18-4725-a9ed-630d7f5d3d07" />

#### やり方
1. 
   <details>
      <summary><code>git add .</code>でコミット予定のステージにファイルを追加する</summary>
      <img width="1126" height="61" alt="20260828234843" src="https://github.com/user-attachments/assets/9068df4e-278e-48e7-a819-f5d505d0fd12" />

      - 成功すると特に何も表示されない
   </details>

2. 
   <details>
      <summary><code>git commit</code>でファイルの追加を記録する</summary>

      - <code>-m</code>のオプションをつけてコミットの内容も一緒に記述しないとvimエディタで書かされるので付けよう。<br>
      - <code>first commit</code>のところは好きな内容に変えても大丈夫です。<br>
      <img width="1126" height="125" alt="20260828235114" src="https://github.com/user-attachments/assets/d0c768d4-252c-44ff-85d3-5133f8d8d5c4" />
   </details>

</td></table>

</details>





<details>
   <summary>【3】リモートリポジトリを作ってそれにローカルリポジトリをコピーする</summary>

<table><td>

## 1. リモートリポジトリを作成する
リモートリポジトリ、ローカルリモートリポジトリについてはここの単語の意ってとこを見てください[[【Git】コマンド一覧と説明]]

#### やり方
1. [[https://github.com/]]にログインする
2. 右上の+ボタンから<code>New repository</code>を選択、または[[https://github.com/new]]にアクセス
3. 
   <details>
      <summary>リポジトリの設定を好きなようにしたらリポジトリを作成する</summary>
      <img width="1072" height="644" alt="image" src="https://github.com/user-attachments/assets/cffc18fd-13c9-4016-affe-6969f8cbe221" />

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
