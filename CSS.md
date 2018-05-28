#### Can I use - CSS 対応状況 -
https://caniuse.com/


#### iPhone や Android のブラウザーは、縦向き (Portrate mode) と横向き (Landscape mode) の文字サイズを自動調整する機能
```
body {
  -webkit-text-size-adjust: 100%;
}
```
#### 影内側
```
box-shadow: 0 0 0 10px #000 inset;
```

#### 天地中央
```
-webkit-transform: translate(-50%,-50%);
    -ms-transform: translate(-50%,-50%);
        transform: translate(-50%,-50%);

-webkit-transform: translateX(-50%);
    -ms-transform: translateX(-50%);
        transform: translateX(-50%);

-webkit-transform: translateY(-50%);
    -ms-transform: translateY(-50%);
        transform: translateY(-50%);
```

#### テキスト両端揃え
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
https://github.com/kyaido/knowledge/issues/14
```
li:nth-child(Xn):nth-last-child(-n+Y) ~ li {
    /* Add style rules */
}
```
#### デザインのアクセントに使えるラインやボーダー
https://coliss.com/articles/build-websites/operation/css/css-snippets-for-borders.html

#### ボーダーいろいろ
https://codepen.io/ibrahimjabbari/pen/ozinB
https://codepen.io/ibrahimjabbari/pen/ozinB
https://codepen.io/ibrahimjabbari/pen/ozinB

#### レース
https://kukuruku.co/post/lace-patterns-in-css/

#### ジグザグ
https://codepen.io/argo49/pen/ztpvb<br>
https://codepen.io/HollowMan/pen/uwstc<br>
https://codepen.io/joeyhoer/pen/EraAu

#### 両脇にライン
https://codepen.io/jackbrewer/pen/yOPege
https://theorthodoxworks.com/web-design/transparent-both-ends-of-the-border-css/

#### タイトル背景にグラデーション
https://codepen.io/murphyrandle/pen/bAjBi

#### グラデーションのボーダー
https://codepen.io/elifitch/pen/dorXeB

#### CSSで三角形
https://saruwakakun.com/html-css/reference/speech-bubble<br>
http://uchimiku-web.blog.jp/archives/64403317.html

#### 囲み枠サンプル
https://saruwakakun.com/html-css/reference/box
https://codepen.io/SirDaev/pen/dYprKz

#### ボタンサンプル
https://saruwakakun.com/html-css/reference/buttons

#### リボンサンプル
https://saruwakakun.com/html-css/reference/ribbon

#### 蛍光ペンサンプル
http://plustrick.com/css_marker/
```
strong {
  background: linear-gradient(transparent 40%, #FFB96D 40%); 
  position: relative;
}
 
strong:before {
    content: "";
    width: 0;
    height: 0;
    border-bottom: 16px solid #FFB96D;
    border-left: 6px solid transparent;
    position: absolute;
    bottom: 0;
    left: -6px;
}
 
strong:after {
    content: "";
    width: 0;
    height: 0;
    border-top: 15px solid #FFB96D;
    border-right: 6px solid transparent;
    position: absolute;
    bottom: 0;
    right: -6px;
}
```

#### CSSで最後の行にだけスタイルを適用する公式 <br>
https://github.com/kyaido/knowledge/issues/14


#### グラデーションで隠したテキストを「もっと見る」でスライド表示 <br>
http://metrograph.jp/gradation_paragraph/<br>
http://metrograph.jp/css_gradation_paragraph/<br>
http://gimmicklog.main.jp/jquery/823/<br>


#### hover　要素以外にも効果をつける
```
.parent:hover > div {
	opacity: 0.5;
}
.parent:hover > div:hover {
	opacity: 1.0;
}
```
http://black-flag.net/css/20110331-2850.html

#### IE用ハック
```
:root .shorei_mov ul {
  margin-top: 30px\0/; /* IE9 */
}
@media all and (-ms-high-contrast: none){
  .shorei_mov ul {
    margin-top: 30px; /* IE10 */
  }
}
_:-ms-lang(x), _::-webkit-meter-bar,.shorei_mov ul {
     margin-top: 30px; /* Edge */
}
```

#### テキストシャドウ
```
text-shadow: black 1px 1px 0px, black -1px 1px 0px,
             black 1px -1px 0px, black -1px -1px 0px;
```

#### minmax()
Media Queries無しでレスポンシブ<br>
https://coliss.com/articles/build-websites/operation/css/how-to-use-minmax.html<br>
https://bitsofco.de/how-the-minmax-function-works/


#### calc()
```
width: calc(33.333% - 20px);
```
http://unitopi.com/css3-calc/
https://codepen.io/dashboard/