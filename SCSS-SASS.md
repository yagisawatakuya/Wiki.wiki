### Sassセレクタまとめ
https://blogs.adobe.com/creativestation/web-practical-sass-02-selector-nesting

### CSS →　Sass/Scss 手動コンパイル
http://css2sass.herokuapp.com/

### Sass/Scss →　CSS 手動コンパイル
https://www.sassmeister.com/

### 参考
```
.block {
  width: 640px;
  margin: 30px auto;
  font-size: 1.6rem;
  line-height: 1.5;

  #{&}_wrap {
    position: relative;
    margin-bottom: 45px;

    @at-root {
      #{&}_content {
        height: 90px;
        overflow: hidden;
      }
      #{&}_txt {
        font-size: 14px;
      }
    }
  }
}
```
https://html5experts.jp/kosei27/3297/

### フォントサイズ自動計算
■ %
```
@function get_pct($size, $basesize:10){  // 第一引数で基準となる画面幅のフォントサイズ、第二引数で基準となる画面幅を入力
  @return $size / $basesize * 100%;
}
@mixin fs_pct($font_size:10) {
  font-size: $font_size * 1px;
  font-size: get_pct($font_size);
}

@include fs_pct(12); //出力
```

■ rem
```
@mixin fs_rem($font_size:10) {
  font-size: $font_size * 1px;
  font-size: $font_size * 1rem;
}

@include fs_rem(12); //出力
```

■ vw
````
@function get_vw($size, $viewport:320){ // 第一引数で基準となる画面幅のフォントサイズ、第二引数で基準となる画面幅を入力
  $rate: 100 / $viewport;
  @return $rate * $size * 1vw;
}
@mixin fs_vw($font_size:10) {
  font-size: $font_size * 1px;
  font-size: get_vw($font_size);
}

@include fs_vw(12); //出力
````