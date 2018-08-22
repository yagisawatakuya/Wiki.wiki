### nodistでNode.jsをバージョン管理
参考サイト<br>
https://qiita.com/satoyan419/items/56e0b5f35912b9374305<br>
https://qiita.com/nt_tn/items/f3193cde496399b41e51<br>
<br>
#### Node.jsのインストール＆バージョン変更
ツール「nodist」を使用して、インストールやバージョン管理を行う。<br>
インストールは下記から「NodistSetup-v0.8.8.exe」を最新版（18.08.21現在）ダウンロードし行う。<br>
https://github.com/marcelklehr/nodist/releases<br>

・nodistのバージョン確認
```
nodist -v
```

・インストール可能なNode.jsのバージョンの一覧を表示
```
nodist dist
```

・任意のバージョンをインストール
```
nodist + バージョン
```

・使用するバージョンを指定する
```
nodist バージョン
```
・確認のためNode.jsのバージョンを確認
```
node -v
```

※Node.jaのVersionが切り替わらない場合<br>
もともと入っているNode.jsをアンインストール


### npmのアップデート
npmとは、Node.jsのパッケージを管理するツールです。

npmのバージョン確認
```
npm --version
```

npmのアップデート
```
npm update -g npm
```

npmのバージョン指定
```
nodist npm バージョン
```


### gulpインストール
参考サイト<br>
https://qiita.com/yokoh9/items/0a69dd5f8753c1ea54f5

gulpをグローバルインストール
```
npm install -g gulp
```
プロジェクトのフォルダに移動し、node.jsモジュールを管理する package.jsonを作成
```
npm init
```
ローカルインストール
```
npm install -D gulp
```
CLIとローカルバージョンが表示確認
```
gulp -v
[xx:xx:xx] CLI version 3.8.11
[xx:xx:xx] Local version 3.8.11
```

gulpfile.js の作成
```
var gulp = require('gulp');

gulp.task('default', function() {
  console.log("Hello World!");
});
```

実行
```
gulp
```
Hello World! が表示されればOK

### 古くなったgulpのプラグインをチェック&更新する方法
参考サイト<br>
http://kenyo--c.com/css/1572/

npm-check-updatesをインストール
```
npm install -g npm-check-updates
```
プロジェクトのフォルダに移動し、バージョン確認
```
ncu
```

アップデート
```
ncu -u
```