- コンソールで色々とします
### githubにあるリポジトリを丸ごとローカルにコピーする : クローン
```
git clone --bare https://github.com/所有者/リポジトリ
```
- 例
```
git clone --bare https://github.com/Y9ijn0okm/YQWiki/
```
-この場合YQWikiというリポジトリがこのコマンドを実行した場所に

### githubにあるリポジトリへローカルのリポジトリを送信する : プッシュ
```
git push --mirror https://github.com/所有者/リポジトリ.git
```