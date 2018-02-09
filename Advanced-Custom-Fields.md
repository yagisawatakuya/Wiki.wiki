基本
```
<?php the_field('text'); ?>
```

画像の出力
```
<?php
  $mainvisual_attachment_id = get_field('img');
  $mainvisual_size = 'full';
  $mainvisual_image = wp_get_attachment_image_src( $mainvisual_attachment_id, $mainvisual_size );
  $mainvisual = $mainvisual_image[0];
  echo $mainvisual;
?>
```

日付
```
<?php
  $week = array( "日", "月", "火", "水", "木", "金", "土" );
  $date = DateTime::createFromFormat('Ymd', get_field('event-date'));
  $datetime = new DateTime($date->format('Y-m-d'));

  echo $date->format('Y'); //年
  echo $date->format('m'); //月
  echo $date->format('d'); //日
  echo $date->format('D'); //曜日
  echo $week[$datetime->format("w")]; //曜日　日本語
?>
```

Relationship
```
<?php
  $relation_posts = get_field('relation');
  if($relation_posts):
?>
<ul>
  <?php foreach( $relation_posts as $post ): ?>
  <li><a href="<?php echo get_permalink( $post->ID ); ?>"><?php echo get_the_title( $post->ID ); ?></a></li>
  <?php endforeach; ?>
</ul>
<?php endif; wp_reset_postdata(); ?>
```
has_sub_field
```
<?php 
  if(get_field("content")): while(has_sub_field("content")):
    if(get_row_layout() == "text"):
      echo get_sub_field('text');
    endif;
  endwhile; endif;
?>
```

指定したget_sub_fieldを一つのみ取出す
```
<?php
  $count = 0;
  while(the_flexible_field("content")):
    if(get_row_layout() == "text"): $count++; // layout - count
      if($count == 1):
        $first_txt = get_sub_field("text");
        $first_row_txt_html = strip_tags($first_txt); //hmtlタグを取り除く
        echo mb_substr($first_row_txt_html, 0, 100, 'UTF-8'), '…'; //文字数100文字に設定
      endif;
    endif;
  endwhile;
?>
```

get_row_layoutの最初にあるテキストを出力
```
<?php
  $rows = get_field ( 'content' );
  $first_row = $rows[0];
  $first_row_txt = $first_row['text'];
  echo $first_row['text'];
?>
```