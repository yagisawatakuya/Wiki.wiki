### Sample
参考：http://www.dataplan.jp/blog/css/3127
```
$(function() {
  
  var $accordion = $(".accordion");

  $accordion.on("click", function() {
    $(this).next().slideToggle();
    $(this).toggleClass("active");
  });
  
});
```

### 本文がグラデーションで消える、続きを読むボタンの作り方
参考：https://zarigani-design-office.com/technology/more_detail_button/
DEMO：https://codepen.io/ccLab/pen/eKBGQY