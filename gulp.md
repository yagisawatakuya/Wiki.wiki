## node.js
nodist依存ファイルのアップデート
```
nodist update
```

node.jsの最新の安定板をインストール
```
nodist stable
```

バージョン確認
```
node -v
```


## MEMO
1. HTML一式をローカルにコピー
2. コマンドラインで"npm install -g gulp-cli"を実行し、PC（グローバル）にgulpをインストール
3. cdコマンドでローカルのHTMLフォルダに移動
4. "npm install"を実行し、プロジェクトの依存パッケージをダウンロード
5. "gulp"を実行しファイル監視を開始
6. "src"フォルダの内容を編集
7. "dist"フォルダに出力されたファイルをFTPでアップロード