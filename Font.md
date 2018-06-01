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

```
@font-face {
  font-family: 'Noto Serif JP';
  font-style: normal;
  font-weight: 400;
  src: local("NotoSerifCJKjp-Regular.otf"),
       local("NotoSerifJP-Regular.otf"),
       url('../fonts/NotoSerifJP-Regular.woff2') format('woff2'),
       url('../fonts/NotoSerifJP-Regular.woff') format('woff');
  font-display: swap;
}

@font-face {
  font-family: 'Noto Serif JP';
  font-style: normal;
  font-weight: 700;
  src: local("NotoSerifCJKjp-Bold.otf"),
       local("NotoSerifJP-Bold.otf"),
       url('../fonts/NotoSerifJP-Bold.woff2') format('woff2'),
       url('../fonts/NotoSerifJP-Bold.woff') format('woff');
  font-display: swap;
}
```
実例<br>
http://text.baldanders.info/remark/2017/12/installing-noto-serif-jp-in-www_baldanders_info/<br>
http://www.baldanders.info/<br>
<br>
参考サイト<br>
https://qiita.com/umeume66/items/01291353fc43c17da992<br>
https://www.tam-tam.co.jp/tipsnote/html_css/post13175.html<br>
https://blog.jxck.io/entries/2016-03-14/web-font-noto-sans.html

#### ##Webフォントサブセット化
##サブセットフォントメーカー<br>
https://opentype.jp/subsetfontmk.htm

##WOFFコンバータ<br>
https://opentype.jp/woffconv.htm

##サイト<br>
https://www.fontconverter.org

参考サイト<br>
https://heysho.com/webfont/<br>
http://brian.hatenablog.jp/entry/how-to-set-web-fonts