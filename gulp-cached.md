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