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

## gulp install
参考：https://ics.media/entry/3290

1.ディレクトリ移動
```
cd ★★★
```

2.package.jsonファイル生成
```
npm init -y
```

3.gulp install
```
npm install -D gulp
```


## BrowserSync install
参考：https://qiita.com/niusounds/items/a95978f9a1cb328d3021

```
// プロジェクトにインストール
npm install browser-sync --save-dev
// グローバルインストール
npm install -g browser-sync
```

gulpfile.js 作成サンプル
```
var gulp = require('gulp');
var browserSync =require('browser-sync');

gulp.task('default', ['browser-sync']);


gulp.task('browser-sync', function() {
    browserSync({
        server: {
             baseDir: "./★★★/"       //対象ディレクトリ
            ,index  : "index.html"      //インデックスファイル
        }
    });
});

//
//ブラウザリロード
//
gulp.task('bs-reload', function () {
    browserSync.reload();
});

//
//監視ファイル
//
gulp.task('default', ['browser-sync'], function () {
    gulp.watch("./★★★/*.html",            ['bs-reload']);
    gulp.watch("./★★★/commons/css/*.css", ['bs-reload']);
    gulp.watch("./★★★/commons/js/*.js",   ['bs-reload']);
});

```

監視対象の指定 サンプル
```
browser-sync start --server --files *.html
browser-sync start --server --files "*.html, *.css, *.js"
browser-sync start --server --files *
```

## MEMO
1. HTML一式をローカルにコピー
2. コマンドラインで"npm install -g gulp-cli"を実行し、PC（グローバル）にgulpをインストール
3. cdコマンドでローカルのHTMLフォルダに移動
4. "npm install"を実行し、プロジェクトの依存パッケージをダウンロード
5. "gulp"を実行しファイル監視を開始
6. "src"フォルダの内容を編集
7. "dist"フォルダに出力されたファイルをFTPでアップロード

## Plugin
http://horicdesign.com/gulp/entry-194.html