1. Install [git](https://git-scm.com/)

2. Install [node.js](https://nodejs.org/en/download/)

3. [Clone this repository](https://help.github.com/articles/cloning-a-repository/) 
    * `git clone https://github.com/overdodactyl/ShadowFox`

4. Install the Gulp CLI 
    * `npm install -g gulp-cli`

5. Install [gulp](https://github.com/gulpjs/gulp) and [gulp-concat-css](https://github.com/mariocasciaro/gulp-concat-css)
    * `npm install --save-dev gulp gulp-concat-css`

6. Run a gulp task predefined in `gulpfile.js`, or create your own.
    * ex: `gulp userContent_all`
    * The following task writes `color_variables.css`, `all_about_pages.css` and all css files in the `userContent-files` directory, _in that order_, to a file called `userContent.css` in the root directory.  

```js
/* Add everything to userContent */
gulp.task('userContent_all', function() {
  return gulp.src(['color_variables.css', 'userContent-files/all_about_pages.css', 'userContent-files/*/*.css'])
    .pipe(concatCss('userContent.css'))
    .pipe(gulp.dest('.'));
});
```

## Why not just use `@import` statements?

(1) CSS [best practice](https://stackoverflow.com/questions/10036977/best-way-to-include-css-why-use-import/10037064#10037064)

(2) Many Linux users reported a Firefox error that prevented the proper `css` files in this repository from being loaded when using import statements.  

   * [Bugzilla link](https://bugzilla.mozilla.org/show_bug.cgi?id=1416184)
