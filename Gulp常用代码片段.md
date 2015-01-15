### watch
```
var sassFiles = ["./css/main.scss", './css/pc_main.scss'];
var jsFiles = ['./js/pc/*.js'];

gulp.task('default', ['sass', 'concat-js-pc'], function() {
  gulp.watch([sassFiles], ['sass']);
  gulp.watch([jsFiles], ['concat-js-pc']);
});
```

### scss
```
var sass = require('gulp-sass');

var sassFiles = ["./css/main.scss", './css/pc_main.scss'];
var targetCssDir = './css/';

gulp.task('sass', function() {
  gulp.src(sassFiles)
    .pipe(sass())
    .pipe(gulp.dest(targetCssDir));
});
```

### concat-js
```
var concat = require('gulp-concat');

var jsFiles = ['./js/pc/*.js'];
var targetJsDir = './js/';

gulp.task('concat-js-pc', function() {
  gulp.src(jsFiles)
    .pipe(concat('main_pc.js'))
    .pipe(gulp.dest(targetJsDir));
})
```