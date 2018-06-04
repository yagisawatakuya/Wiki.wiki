### 画像の圧縮
gulp-tinypng-compres<br>
https://www.npmjs.com/package/gulp-tinypng-compress<br>
<br>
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