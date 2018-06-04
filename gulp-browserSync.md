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