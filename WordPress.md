カスタム投稿の記事がページ送りで反映されない場合の対応<br>
原因：ホームでは通常のポスト数でページ数を判断しているため
```
add_action( 'pre_get_posts', 'home_posts_type' );
function home_posts_type( $wp_query ) {
  if ( ! is_admin() && $wp_query->is_main_query() && $wp_query->is_home() ) {
    $wp_query->set( 'post_type', array( 'カスタム投稿' ) );
  }
}
```

先頭表示を使用した場合の表示件数のズレ対応(無限スクロール)
```
<?php
  $page_list = 10; //1ページあたりの表示件数

  // 先頭固定表示の投稿を表示があった場合の表示数変更
  // 1ページ目だった場合
  if(is_home() && !is_paged()):
    $sticky = get_option( 'sticky_posts' );
    if ( isset($sticky[0]) ):
      $list_cnt = $page_list - 1; // 先頭固定表示がある場合
    else:
      $list_cnt = $page_list; // 先頭固定表示がない場合
    endif;
  // 2ページ以降の場合
  else :
    $list_cnt = $page_list;
  endif;

  $paged = (int) get_query_var('paged');
  $args = array(
    'posts_per_page' => $list_cnt,
    'paged' => $paged,
    'orderby' => 'post_date',
    'post_type' => $page_state,
    'post_status' => 'publish',
  );
  $the_query = new WP_Query($args);

  if ( $the_query->have_posts() ) :
    while ( $the_query->have_posts() ) : $the_query->the_post();

      echo the_title();

    endwhile;
  endif;
  wp_reset_postdata();

?>
```