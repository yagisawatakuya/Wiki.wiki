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
・対象ディレクトリとインデックスファイルの指定
```
      Local: http://localhost:3000
    External: http://192.168.0.57:3000
 -------------------------------------
          UI: http://localhost:3001
 UI External: http://192.168.0.57:3001
```