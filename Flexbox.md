### CSS3 Flexbox<br>
```
display: -webkit-flex;
display: -moz-flex;
display: -ms-flex;
display: -o-flex;
display: flex;
```
https://liginc.co.jp/web/html-css/css/21024<br>
#### 折り返しを許可
```
-webkit-flex-wrap: wrap;
flex-wrap: wrap;
```
#### 並ぶ順序逆
```
-webkit-box-direction: reverse;
-ms-flex-direction: row-reverse;
flex-direction: row-reverse;
```
#### アイテムを均等に分散する
```
justify-content: space-between
```

#### アイテムを中央付近に配置する
```
align-items: center; 
```

#### IE9でFlexboxが使えるjs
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


### Flexbox で全体を中央に配置しつつ最後の行を左揃えにする
参考：https://qiita.com/QUANON/items/e14949abab3711ca8646#%E8%A7%A3%E6%B1%BA%E7%AD%96<br>
CODEPEN：https://codepen.io/ccLab/pen/rZOpNo