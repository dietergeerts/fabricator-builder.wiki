# THIRD-PARTY DEPENDENCIES

> Including third-party dependencies in your toolkit

Fabricator Builder makes it easy to include a third-party library like [jQuery](http://jquery.com/) in your toolkit.

## Using Webpack to bundle dependencies

Fabricator Builder uses [Webpack](http://webpack.github.io/) to bundle modules using the 
[CommonJs](http://webpack.github.io/docs/commonjs.html) module syntax:

```javascript
/* path/to/my-module.js */
module.exports = {
  foo: function() {
    return 'bar';
  }
};
```

```javascript
/* path/to/toolkit.js */
var myModule = require('./my-module');
myModule.foo(); // 'bar'
```

In the above example, webpack will find all the dependencies and output a single file that contains both `my-module.js`
and `toolkit.js`.

## Pre-compile your files

Because Fabricator Builder is used directly in [gulp](http://gulpjs.com/), you have the ability to pre-compile your 
files before serving them to the builder, this enables you to run toolkit specific things like 
[ngAnnotate](https://www.npmjs.com/package/gulp-ng-annotate) or 
[ngTemplateCache](https://www.npmjs.com/package/gulp-angular-templatecache) if you are working with 
[AngularJS](https://angularjs.org/) for example.
