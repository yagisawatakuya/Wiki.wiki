iPhone や Android のブラウザーは、縦向き (Portrate mode) と横向き (Landscape mode) の文字サイズを自動調整する機能
```
body {
  -webkit-text-size-adjust: 100%;
}
```

複数行あった場合の最後の行に適用（Xはカラムの数、Yはカラムの数+1）
https://github.com/kyaido/knowledge/issues/14
```
li:nth-child(Xn):nth-last-child(-n+Y) ~ li {
    /* Add style rules */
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

游ゴシック体
```
font-family: "游ゴシック体", "Yu Gothic", YuGothic, 'Hiragino Kaku Gothic Pro', 'ヒラギノ角ゴ Pro W3', Meiryo, メイリオ, sans-serif;
```

游明朝
```
font-family:"游明朝", YuMincho, "ヒラギノ明朝 ProN W3", "Hiragino Mincho ProN", "HG明朝E", "ＭＳ Ｐ明朝", "ＭＳ 明朝", serif;
```

cssで「...」つける
```
display: -webkit-box;
-webkit-box-orient: vertical;
-webkit-line-clamp: 2;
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