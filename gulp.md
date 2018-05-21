ナチュラルプランツ
natural_plants


npm uninstall autoprefixer --save-dev
npm uninstall browser-sync --save-dev
npm uninstall gulp --save-dev
npm uninstall gulp-cached --save-dev
npm uninstall gulp-changed --save-dev
npm uninstall gulp-imageoptim --save-dev
npm uninstall gulp-plumber --save-dev
npm uninstall gulp-postcss --save-dev
npm uninstall gulp-rename --save-dev
npm uninstall gulp-sass --save-dev

https://gitlab.com/stekwired_group/natural-plants/natural_plants.git


npm uninstall autoprefixer browser-sync --save-dev

npm uninstall gulp gulp-cached gulp-changed gulp-imageoptim gulp-plumber gulp-postcss gulp-rename gulp-sass --save-dev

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
npm install gulp --save-dev
```

※gulp uninstall 
```
npm uninstall プラグイン名 --save-dev
```


## gulp構築

### Sassをコンパイル
・gulp-sass インストール
```
npm install gulp-sass --save-dev
```
・gulpfile.jsに下記記述
```
// プラグインを読み込む
var sass = require('gulp-sass');
```
```
gulp.task('default', ['watch', 'scss']);
```
```
// 自動コンパイル
gulp.task('watch', () => {
  gulp.watch(`./src/**/scss/**/*.scss`, ['scss']);
});
```
「/**/」ミニマッチ
scssディレクトリの間にディレクトリがいくつあっても、無くても対象とする
```
// scss - sassファイルコンパイル
gulp.task("scss", () => {
  //ファイルの参照先を指定
  gulp.src('./src/**/scss/**/*.scss', {base: './src/'}) // base - 階層構造を維持したまま出力
    // アプトプットスタイルにコンパイル
    .pipe(sass({
      outputStyle: 'expanded'
    }))
    //処理を行ったファイルの保存先を指定
    .pipe(gulp.dest('./src/'));
});
```
```
// scss - sassファイルコンパイル
gulp.task("scss", () => {
  //ファイルの参照先を指定
  gulp.src('./src/**/scss/**/*.scss', {base: './src/'}) // base - 階層構造を維持したまま出力
    // アプトプットスタイルにコンパイル
    .pipe(sass({
      outputStyle: 'expanded'
    }))
    //処理を行ったファイルの保存先を指定
    .pipe(gulp.dest('./src/'));
});
```

### css ⇔ Scss　ディレクトリをリネーム
・gulp-rename インストール
```
npm install gulp-rename --save-dev
```
・gulpfile.jsに下記記述
```
// プラグインを読み込む
var rename = require( 'gulp-rename' );
```
・gulp.task("scss", () => {の中に記述
```
.pipe(rename((path) => {
  path.dirname = path.dirname.replace('scss', 'css');
}))
```


### エラー時にwatchを止めない
・gulp-plumber インストール
```
npm install gulp-plumber --save-dev
```
・gulpfile.jsに下記記述
```
// プラグインを読み込む
var rename = require( 'gulp-rename');
```
・gulp.task("scss", () => {の中に記述
```
.pipe(plumber())
```


### 更新のあったファイルのみを実行
・gulp-cached インストール
```
npm install gulp-cached --save-dev
```
・gulpfile.jsに下記記述
```
// プラグインを読み込む
var cache = require('gulp-cached');
```
・gulp.task("scss", () => {の中に記述
```
.pipe(cache('sass'))
```


### ベンダープリフィックス自動追加
・gulp-postcss、autoprefixer インストール
```
npm install autoprefixer --save-dev
npm install gulp-postcss --save-dev
//npm i gulp-postcss -D ←短縮版
```
・gulpfile.jsに下記記述
```
// プラグインを読み込む
var autoprefixer = require('autoprefixer');
var postcss = require('gulp-postcss');
```
例
```
.pipe(postcss([
  autoprefixer({
    browsers: [
      'ie >= 11',
      'last 2 Edge versions',
      'last 2 Chrome versions',
      'last 2 Firefox versions',
      'last 2 Safari versions',
      'iOS >= 9.3',
      'Android >= 4.2'
    ]
  })
]))
```

### BrowserSyncインストール
```
npm install browser-sync --save-dev
```
・gulpfile.jsに下記記述
```
// server追加
gulp.task('default', ['watch', 'scss', 'server']);
```
・ブラウザのリロードを自動化
```
gulp.task('watch', () => {
  gulp.watch(`./src/**/scss/**/*.scss`, ['scss']);
  gulp.watch(`./src/**/*`, ['server-reload']);
});

gulp.task('server-reload', () => {
  browserSync.reload();
});
```
・対象ディレクトリとインデックスファイルの指定
```
gulp.task('server', () => {
  browserSync({
    server: {
      baseDir: './src/',
      index: 'index.html'
    }
  });
});
```


### 最終gulpfile.js
<details>

```
// plugin - 読み込み
var autoprefixer = require('autoprefixer');
var browserSync = require('browser-sync');
var gulp = require('gulp');
var cache = require('gulp-cached');
var plumber = require('gulp-plumber');
var postcss = require('gulp-postcss');
var rename = require( 'gulp-rename');
var sass = require('gulp-sass');


gulp.task('default', ['watch', 'scss', 'server']);

// watch - 監視
gulp.task('watch', () => {
  gulp.watch(`./src/**/scss/**/*.scss`, ['scss']);
  gulp.watch(`./src/**/*`, ['server-reload']);
});

// scss - sassファイルコンパイル
gulp.task("scss", () => {

  //ファイルの参照先を指定
  gulp.src('./src/**/scss/**/*.scss', {base: './src/'})// base - 階層構造を維持したまま出力

    // エラー時にwatchを止めない
    .pipe(plumber())

    // 更新のあったファイルのみを実行
    .pipe(cache('sass'))

    // アプトプットスタイルにコンパイル
    .pipe(sass({
      outputStyle: 'expanded'
    }))

    // ベンダープリフィックス自動追加
    .pipe(postcss([
      autoprefixer({
        browsers: [
          'ie >= 11',
          'last 2 Edge versions',
          'last 2 Chrome versions',
          'last 2 Firefox versions',
          'last 2 Safari versions',
          'iOS >= 9.3',
          'Android >= 4.2'
        ]
      })
    ]))

    // css ⇔ Scss　リネーム
    .pipe(rename((path) => {
      path.dirname = path.dirname.replace('scss', 'css');
    }))

    //処理を行ったファイルの保存先を指定
    .pipe(gulp.dest('./src/'));

});

// browserSync - 対象ディレクトリとインデックスファイルの指定
gulp.task('server', () => {
  browserSync({
    server: {
      baseDir: './src/',
      index: 'index.html'
    }
  });
});

// ブラウザのリロードを自動化
gulp.task('server-reload', () => {
  browserSync.reload();
});

```

</details>

<hr>

## MEMO
1. HTML一式をローカルにコピー
2. コマンドラインで"npm install -g gulp-cli"を実行し、PC（グローバル）にgulpをインストール
3. cdコマンドでローカルのHTMLフォルダに移動
4. "npm install"を実行し、プロジェクトの依存パッケージをダウンロード
5. "gulp"を実行しファイル監視を開始
6. "src"フォルダの内容を編集
7. "dist"フォルダに出力されたファイルをFTPでアップロード

### 参考
http://horicdesign.com/gulp/entry-194.html<br>
https://hatsuka.info/coding/gulp<br>
http://satohmsys.info/gulp-scss-compile/<br>
https://blog.mismithportfolio.com/web/20160911postcss<br>
http://cly7796.net/wp/other/to-copy-the-development-directory-in-gulp/<br>
https://qiita.com/toshihirock/items/b6d8193f83d5d6ee2002<br>
https://qiita.com/morishitter/items/46c751b9df09eeef2d7e<br>
https://qiita.com/youthkee/items/f456fb5730655cc8f9c2

### 画像の圧縮
・gulp-tinypng-compres　インストール
```
npm install gulp-tinypng-compress --save-dev
```
・gulpfile.jsに下記記述
```
var tinyping = require('gulp-tinypng-compress');
```
```
// 画像の圧縮
gulp.task('tinypng', function () {
  gulp.src([`${dir.src}/**/img/**/*.{png,jpg,jpeg}`])
    .pipe(tinyping({
      key: '★★★' // TinyPNGのAPI Key
    }))
    .pipe(gulp.dest('./src/_dist'));
});
```
参考：https://kuroeveryday.blogspot.jp/2015/10/gulp-tinypng-compress.html

### BrowserSync install
<details>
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
</details>

### Electron
・実行ファイルの作成
```
electron-packager ./ sample ––platform=darwin,win32 ––arch=x64 ––version=2.0.0
```

## パッケージ アンインストール
```
npm uninstall パッケージ --save-dev
npm uninstall パッケージ --save
```