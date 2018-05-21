##### Can I use - CSS 対応状況 -
https://caniuse.com/


游ゴシック体
```
font-family: "游ゴシック体", "Yu Gothic", YuGothic, 'Hiragino Kaku Gothic Pro', 'ヒラギノ角ゴ Pro W3', Meiryo, メイリオ, sans-serif;
```

游明朝
```
font-family:"游明朝", YuMincho, "ヒラギノ明朝 ProN W3", "Hiragino Mincho ProN", "HG明朝E", "ＭＳ Ｐ明朝", "ＭＳ 明朝", serif;
```

iPhone や Android のブラウザーは、縦向き (Portrate mode) と横向き (Landscape mode) の文字サイズを自動調整する機能
```
body {
  -webkit-text-size-adjust: 100%;
}
```

天地中央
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

テキスト両端揃え
```
text-align: justify;
text-justify: inter-ideograph;
```

cssで「...」つける
```
display: -webkit-box;
-webkit-box-orient: vertical;
-webkit-line-clamp: 2;
```

複数行あった場合の最後の行に適用（Xはカラムの数、Yはカラムの数+1）
https://github.com/kyaido/knowledge/issues/14
```
li:nth-child(Xn):nth-last-child(-n+Y) ~ li {
    /* Add style rules */
}
```

IE用ハック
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

CSS3 Flexbox<br>
https://liginc.co.jp/web/html-css/css/21024<br>
・折り返しを許可
```
-webkit-flex-wrap: wrap;
flex-wrap: wrap;
```
・並ぶ順序逆
```
-webkit-box-direction: reverse;
-ms-flex-direction: row-reverse;
flex-direction: row-reverse;
```
IE9でFlexboxが使えるjs
```
<script src="https://code.jquery.com/jquery-3.2.1.min.js"></script>
<!--[if lte IE 9]>
<script src="flexibility.js"></script>
<script>
    $(function(){
        flexibility(document.documentElement);
    });
</script>
<![endif]-->
```
https://github.com/jonathantneal/flexibility<br>
<br>

CSSで三角形<br>
https://saruwakakun.com/html-css/reference/speech-bubble<br>
http://uchimiku-web.blog.jp/archives/64403317.html

囲み枠サンプル<br>
https://saruwakakun.com/html-css/reference/box

リボンサンプル<br>
https://saruwakakun.com/html-css/reference/ribbon

蛍光ペンサンプル<br>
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

Webフォントの利用を指定する@font-face
```
@font-face {
  font-family: "DINCondensed-Bold";
  font-weight: 700;
  font-style: normal;
  src:
    url(fonts/DINCondBold/DINCondBold.eot?#iefix) format("embedded-opentype"),
    url(fonts/DINCondBold/DINCondBold.woff) format("woff"),
    url(fonts/DINCondBold/DINCondBold.ttf) format("truetype"),
    url(fonts/DINCondBold/DINCondBold.svg#DINCondBold) format("svg");
}

body {
  font-family: "DINCondensed-Bold";
}
```

CSSで最後の行にだけスタイルを適用する公式 <br>
https://github.com/kyaido/knowledge/issues/14

グラデーションで隠したテキストを「もっと見る」でスライド表示 <br>
http://metrograph.jp/gradation_paragraph/<br>
http://metrograph.jp/css_gradation_paragraph/<br>
http://gimmicklog.main.jp/jquery/823/<br>
<br>
反転
```
// 左右反転
transform: scale(-1, 1);
// 上下反転
transform: scale(1, -1);
```
http://blog.yuhiisk.com/archive/2016/09/02/css-flip-horizontal.html
<br>
<br>
hover　要素以外にも効果をつける
```
.parent:hover > div {
	opacity: 0.5;
}
.parent:hover > div:hover {
	opacity: 1.0;
}
```
http://black-flag.net/css/20110331-2850.html