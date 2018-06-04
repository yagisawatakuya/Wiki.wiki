### ディレクトリをリネーム
##gulp-rename<br>
https://www.npmjs.com/package/gulp-plumber<br>
<br>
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