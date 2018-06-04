### エラー時にwatchを止めない
https://www.npmjs.com/package/gulp-plumber<br>
<br>
・gulp-plumber インストール
```
npm install gulp-plumber --save-dev
```
・gulpfile.jsに下記記述
```
// プラグインを読み込む
var rename = require('gulp-rename');
```
・gulp.task("**", () => {の中に記述
```
.pipe(plumber())
```