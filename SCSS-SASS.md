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