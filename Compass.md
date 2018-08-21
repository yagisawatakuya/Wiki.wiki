## MEMO
https://blog.codecamp.jp/compass-basic

インストール<br>
https://qiita.com/daichi87gi/items/2df6f4917630c6f1b948<br>
<br>
cd desktop<br>
cd プロジェクト用のフォルダ<br>
compass create → プロジェクトを作成する<br>
compass watch →  監視・CSSファイルを出力<br>

## SassとCompassをアップデート方法(Windows)

■バージョン確認
gemのバージョン確認
```
gem -v
```
Sassのバージョン確認
```
sass -v
```
Compassのバージョン確認
```
compass -v
```

■アップデート
gemのアップデート
```
gem update --system
```
※下記エラーが起きた場合
```
ERROR:  While executing gem ... (Gem::RemoteFetcher::FetchError)
SSL_connect returned=1 errno=0 state=SSLv3 read server certificate B: certificate verify failed (https://api.rubygems.org/specs.4.8.gz)
```
原因：SSL証明書が古い<br>
エラーが起きた場合の参考：https://qiita.com/J_Sugar__/items/af0429ee61e21e0febfc<br>
以下実行
```
gem install rubygems-update --source http://rubygems.org/
```
```
update_rubygems
```
Sassのアップデート
```
gem update sass
```
Compassのアップデート
```
gem update compass
```

■Compass監視
```
compass watch
```
※メモ
```
Compass is watching for changes. Press Ctrl-C to Stop.
翻訳：コンパスは変更を監視しています。停止するにはCtrl + Cを押します。
```