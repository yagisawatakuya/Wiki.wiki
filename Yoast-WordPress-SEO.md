
### ##ページのタイトルカスタマイズ
```
wp_seo_get_bc_title

function filter_wp_seo_get_bc_title( $link_text, $id ) { 
    // make filter magic happen here... 
    return $link_text; 
}; 
  
// add the filter 
add_filter( 'wp_seo_get_bc_title', 'filter_wp_seo_get_bc_title', 10, 2 ); 
```


### ##メタキーワードをカスタマイズ
```
wpseo_metakeywords

// define the wpseo_metakeywords callback 
function filter_wpseo_metakeywords( $trim ) { 
    // make filter magic happen here... 
    return $trim; 
}; 
         
// add the filter 
add_filter( 'wpseo_metakeywords', 'filter_wpseo_metakeywords', 10, 1 );
```


### ##パンくずのリンクをカスタマイズ
```
wpseo_breadcrumb_output

function filter_wpseo_breadcrumb_output( $output ) { 
    // make filter magic happen here... 
    return $output; 
}; 
         
// add the filter 
add_filter( 'wpseo_breadcrumb_output', 'filter_wpseo_breadcrumb_output', 10, 1 ); 
```