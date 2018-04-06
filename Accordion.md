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