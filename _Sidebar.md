var gulp          = require('gulp');
var gzip          = require('gulp-gzip');
var test01      = './test01/**/*.{css,js}';
var test01_gzip = './test01/';
var test02      = './test02/**/*.{css,js}';
var test02_gzip = './test02/';

gulp.task('gzip', () => {

  gulp.src(test01)
    .pipe(gzip())
    .pipe(gulp.dest(test01_gzip));
  
  gulp.src(test02)
    .pipe(gzip())
    .pipe(gulp.dest(test02_gzip));

});

gulp.task('watch', () => {
  gulp.watch([test01, test02], ['gzip']);
});

gulp.task('default', ['watch', 'gzip']);


* [[Home]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/Home/_edit)
* [[Bookmark]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/Bookmark/_edit)
* [[HTML]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/HTML/_edit)
* [[CSS]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/CSS/_edit)
  * [[Flexbox]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/flexbox/_edit)
  * [[CSS Grid]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/css_grid/_edit)
  * [[CSS Animations]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/css_animations/_edit)
  * [[Gradation]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/gradation/_edit)
  * [[hover]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/gradation/_edit)
  * [[Vendor Prefix]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/hover/_edit)
  * [[Font]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/font-face/_edit)
* [[SCSS SASS]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/SCSS-SASS/_edit)
* [[jQuery]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/jQuery/_edit)
  * [[Slide]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/slide/_edit)
  * [[Accordion]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/accordion/_edit)
  * [[Scroll Event]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/scroll_event/_edit)
  * [[Tooltip]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/tooltip/_edit)
  * [[Drop]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/drop/_edit)
  * [[nanoJS]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/nanojs/_edit)
* [[PHP]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/PHP/_edit)
* [[WordPress]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/WordPress/_edit)
  * [[WooCommerce]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/woocommerce/_edit)
  * [[Custom Post]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/Custom-Post/_edit)
  * [[Advanced Custom Fields]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/Advanced-Custom-Fields/_edit)
  * [[WordPress Popular Posts]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/WordPress-Popular-Posts/_edit)
  * [[Yet Another Related Posts Plugin]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/Yet-Another-Related-Posts-Plugin/_edit)
* [[AnimateCC]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/animatecc/_edit)
* [[Command prompt]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/git/_edit)
* [[Git]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/gulp/_edit)
* [[gulp]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/gulp/_edit)
  * [[gulp-sass]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/gulp-sass/_edit)
  * [[gulp-rename]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/gulp-rename/_edit)
  * [[gulp-plumber]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/gulp-plumber/_edit)
  * [[gulp-autoprefixer]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/gulp-autoprefixer/_edit)
  * [[gulp-cached]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/gulp-cached/_edit)
  * [[gulp-browserSync]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/browserSync/_edit)
  * [[gulp-tinypng-compres]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/browserSync/_edit)
* [[Compass]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/compass/_edit)
* [[SVG]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/SVG/_edit)
* [[Firebase]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/firebase/_edit)
* [[htaccess]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/htaccess/_edit)
* [[SSL]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/ssl/_edit)
* [[tool]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/tool/_edit)
* [[Editor]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/editor/_edit)
* [[MEMO]] [:pencil:](https://github.com/yagisawatakuya/Wiki/wiki/memo/_edit)