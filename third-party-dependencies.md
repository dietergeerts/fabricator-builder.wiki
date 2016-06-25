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

## Handling modules that do not use CommonJS

Many modules are just plain JavaScript files that don't use the CommonJS module syntax; an example might be a jQuery 
plugin.

Fabricator Builder includes both the [Imports Loader](https://github.com/webpack/imports-loader) and the 
[Scripts Loader](https://github.com/webpack/script-loader) to handle these cases.

#### IMPORTS LOADER

```javascript
// installed via NPM
var $ = require('jquery');

// installed via Bower
require('imports?$=jquery!somePlugin/dist/plugin');

$('#my-button').somePlugin();
```

#### SCRIPTS LOADER

> This loader evaluates code in the global context, just like you would add the code into a script tag. In this mode, 
every normal library should work. require, module, etc. are undefined.

> Note: The file is added as a string to the bundle. It is not minimized by webpack, so use a minimized version. There 
is also no dev tool support for libraries added by this loader.  

```javascript
require('script!anotherLib/lib/another-lib');
```

## Pre-compile your files

Because Fabricator Builder is used directly in [gulp](http://gulpjs.com/), you have the ability to pre-compile your 
files before serving them to the builder, this enables you to run toolkit specific things like 
[ngAnnotate](https://www.npmjs.com/package/gulp-ng-annotate) or 
[ngTemplateCache](https://www.npmjs.com/package/gulp-angular-templatecache) if you are working with 
[AngularJS](https://angularjs.org/) for example.

This also is great for the case that you don't want or can't use webpack. You can then compile to one file, and give 
that to Fabricator Builder, which will just work for webpack.
