

#### iPhone や Android のブラウザーは、縦向き (Portrate mode) と横向き (Landscape mode) の文字サイズを自動調整する機能
```
// 自動調整オフ
body {
  -webkit-text-size-adjust: 100%;
}
```

#### 中央寄せ
```
-webkit-transform: translateX(-50%);
-ms-transform: translateX(-50%);
transform: translateX(-50%);

-webkit-transform: translate(-50%,-50%);
	-ms-transform: translate(-50%,-50%);
		transform: translate(-50%,-50%);
```

#### Velocity.js
Javascriptのアニメーション処理を高速化するプラグイン<br>
http://www.tam-tam.co.jp/tipsnote/javascript/post6746.html

#### CSSでテキストの両端揃え
```
text-align: justify;
text-justify: inter-ideograph;
```

#### cssで「...」つける
```
display: -webkit-box;
-webkit-box-orient: vertical;
-webkit-line-clamp: 2;
```
#### 複数行あった場合の最後の行に適用（Xはカラムの数、Yはカラムの数+1）
```
li:nth-child(Xn):nth-last-child(-n+Y) ~ li {
    /* Add style rules */
}
```
https://github.com/kyaido/knowledge/issues/14