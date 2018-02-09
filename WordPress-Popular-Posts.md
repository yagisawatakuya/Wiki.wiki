出力例
```
<?php
  $args = array(
    'range' => 'all',
    'order_by' => 'views',
    'post_type' => 'article',
    'stats_comments' => '0',
    'limit' => 3,
    'stats_views' => '0',
    'wpp_start' => '<div class="ranking">',
    'wpp_end' => '</div>',
  );
  wpp_get_mostpopular($args);
?>
```