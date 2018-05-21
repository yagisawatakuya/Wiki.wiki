font-family
```
// 游ゴシック体
font-family: "游ゴシック体", "Yu Gothic", YuGothic, 'Hiragino Kaku Gothic Pro', 'ヒラギノ角ゴ Pro W3', Meiryo, メイリオ, sans-serif;

// 游明朝
font-family:"游明朝", YuMincho, "ヒラギノ明朝 ProN W3", "Hiragino Mincho ProN", "HG明朝E", "ＭＳ Ｐ明朝", "ＭＳ 明朝", serif;
```

### @font-face
テキストを表示するための独自フォントを指定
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

#### ##Google Fonts「Noto Serif CJK JP」設置方法
https://qiita.com/umeume66/items/01291353fc43c17da992<br>
https://www.tam-tam.co.jp/tipsnote/html_css/post13175.html<br>
https://www.fontconverter.org/