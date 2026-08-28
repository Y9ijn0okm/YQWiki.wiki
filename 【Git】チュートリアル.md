* Windowsでの操作を前提としています
* Gitはコマンドライン(コンソール or シェル or ターミナル)だけで全ての操作ができます


## 【チュートリアルその1】リポジトリの作成して、そのリポジトリをGithubに登録する

<br>

<details>
   <summary>【第一章】コマンドラインの準備</summary>

<table><td>

## 1. シェルを開く
- このウィンドウを出したい<br><img width="1127" height="211" alt="20260828191636" src="https://github.com/user-attachments/assets/9ebf13f5-0df6-4d4a-9a12-b2c46287be44" />

#### やり方
1. タスクバーにあるWindowsマークからターミナルを開く
   <details>
   <summary>Windowsマークを<code>右クリック</code> → <code>ターミナル</code>を選ぶ</summary>
   <img width="259" height="627" alt="image" src="https://github.com/user-attachments/assets/80035828-ff8c-4187-ac98-3cd51c5afa21" />
   </details>

</td></table>

<br>
<table><td>

## 2. シェルプロセスの作業ディレクトリをプログラムがあるディレクトリに変更する
- プログラムのディレクトリとシェルの作業ディレクトリを一緒にしたい<br><img width="1138" height="300" alt="20260828204353" src="https://github.com/user-attachments/assets/22eb018e-c8b5-4be7-bc3a-7529875d4988" />
   > エクスプローラーの方はC:とUsersが省略されてますね

#### やり方
1. プログラムがあるディレクトリのアドレスをコピー
   <details>
   <summary>アドレスのところで右クリックするとコピーができる</summary>
   <img width="1066" height="222" alt="20260828184034" src="https://github.com/user-attachments/assets/12ca2e45-140e-45fa-8764-e2ee669d08a5" />
   </details>

2. シェルプロセスの作業ディレクトリ（カレントディレクトリ）を変更する
   <details>
   <summary>さっき開いたシェルに<code>cd </code>を入力、その後ろにコピーしたアドレスを張り付けて<code>Enterキー</code>を押します</summary>
   <img width="1127" height="211" alt="20260828191636" src="https://github.com/user-attachments/assets/9ebf13f5-0df6-4d4a-9a12-b2c46287be44" /><br>
   <img width="1127" height="211" alt="20260828191650" src="https://github.com/user-attachments/assets/ec0b06b8-3610-4dbf-a59c-0ac0d537a87d" />

   > コピーは<code>Ctrl + V</code>はもちろん<code>右クリック</code>でもできます<br>
   > cdとアドレスの間のスペースを忘れずに！
   </details>
3. 終わり
</td></table>

<br>
<table><td>

## 【別のやり方】作業ディレクトリから直接シェルを開く
* シェルを開く、シェルプロセスの作業ディレクトリをプログラムがあるディレクトリに変更するが一緒になったやり方
1. プログラムがあるディレクトリで<code>右クリック</code> → <code>ターミナルで開く</code>
   <details>
   <summary>プログラムがあるディレクトリで<code>右クリック</code></summary>
   <img width="1224" height="607" alt="20260828181216" src="https://github.com/user-attachments/assets/0433378f-92f8-4eb0-8c87-8233d2e39df3" />
   </details>

   <details>
   <summary><code>ターミナルで開く</code>を押すと作業ディレクトリがターミナルを開いたディレクトリになった状態でPowerShellが出てくる</summary>
   <img width="1127" height="211" alt="20260828181644" src="https://github.com/user-attachments/assets/3549fde8-b125-4195-aa00-f877f3fbf6bb" />
   </details>

2. 終わり

</td></table>

</details>



---

<details>
   <summary>【第二章】リポジトリの準備</summary>

</details>
