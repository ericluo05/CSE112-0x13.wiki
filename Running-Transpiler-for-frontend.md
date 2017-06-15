# Adding Transpiler from ES6 to ES5

Currently because not all utilized browsers have full support for ES6 it is necessary to transpile client-side code to ES5 so that it runs on all browsers. This may eventually be fixed. A good way to find out is to look at [this](https://kangax.github.io/compat-table/es6/). 


Based on the tutorial from [here](https://www.barbarianmeetscoding.com/blog/2016/02/21/start-using-es6-es2015-in-your-project-with-babel-and-gulp/)
## Install dependencies 
**gulp**: (--save-dev save these packages as dependencies, under package.json)
```
    npm install [--save-dev] gulp-babel babel-preset-es2015 gulp-print gulp-clean
```
## Babel tasks into _gulpfile.js_
Import libraries add the beginning of the file
``` js
    var babel = require('gulp-babel'),
        print = require('gulp-print'),    // for printing
        clean = require('gulp-clean');
```
Add 'build_clean' and 'babel' task. Task 'babel' depend on Task 'build_clean'. Since only the JavaScript files sent to the end user needs to be transpiled to ES5, we will only transpile the files in `public/js`

**Note: Do not write new code into `js` folder because transpiler will clean the directory every time it runs. Please put all the es6 style files in js_es6 folder instead!**
``` js
    /**
    * add Gulp-clean
    */
    gulp.task('build_clean', () => {
      // make read = false to speed up the process
      return gulp.src('public/js/*.js', {read: false})
            .pipe(clean());
    })

    /*
    * Babel Transpiler support, depend on build_clean
    */
    gulp.task('babel', ['build_clean'], () => {
      return gulp.src(['public/js_es6/*.js'])
            .pipe(print())
            .pipe(babel({ presets: ['es2015'] }))
            .pipe(gulp.dest('public/js'));
    });
```
## Running transpiler
To run the transpiler, use:
```
    gulp transpile
```