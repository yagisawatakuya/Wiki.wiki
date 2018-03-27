## Webサイトのメンテナンス中画面を出す正しい作法と.htaccessの書き方
https://webtan.impress.co.jp/e/2009/06/16/5880

## Basic認証

.htaccess
```
AuthType Basic
AuthName "Input your ID and Password."
AuthUserFile /home/ドメイン名/フォルダ名/.htpasswd
require valid-user
```
※AuthUserFileのパスが不明な場合、phpファイルに下記入力で調べる
```
<?php echo __FILE__; ?>
```


.htpasswd
```
//ユーザー名 ：エンコードされたパスワード
admin:yExaSiqDuWObk
```
http://www.luft.co.jp/cgi/htpasswd.php