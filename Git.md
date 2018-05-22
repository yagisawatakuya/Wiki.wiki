### SSH鍵認証
1. テキストコマンドを開く
2. ssh用のフォルダを作る
```
mkdir c:\Users\XXXXX\.ssh
```
3. 鍵を生成する
```
ssh-keygen
```
4. GitHubなどにssh鍵認証を登録する<br>
https://qiita.com/digdagdag/items/9e5c061e7d86e0af9a57<br>
https://qiita.com/redamoon/items/07e445d1fce360cb5fa3<br>
http://morizyun.github.io/blog/ssh-key-bitbucket-github/

 

### ファイル/ディレクトリの除外
.gitignore 作成
```
# ファイル名
sample.html

# ファイルの種類を指定
*.html
!sample.html //htmlファイルを管理外とするが、sample.htmlだけは管理対象とする

# ディレクトリ
work/
```
https://techacademy.jp/magazine/10179


### 破棄
修正前の状態に戻す