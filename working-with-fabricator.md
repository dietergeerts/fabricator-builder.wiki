# WORKING WITH FABRICATOR BUILDER

> A look at how Fabricator Builder is setup and an explanation of some of it's features.

## Running and Building

Fabricator Builder can be run in your gulp task like so:

```javascript
var fabricator = require('fabricator-builder');
var gulp       = require('gulp');
var gutil      = require('gulp-util');

gulp.task('default', function () {
    fabricator(require('./fabricatorConfig'), gutil.env.dev);
    
    // If dev option is on, Fabricator Builder will have browserSync setup!
    // So we can now add watchers, to re-run our own preparation tasks.
    if (gutil.env.dev) {
    
        gulp.watch('./test/assets/scripts/**/*.js', ['scripts:prepare']);
    }
});
```

##### The dev option

Fabricator Builder will run differently depending on this option (as second argument):

- When true, it will build, serve and watch for changes, so you can develop easily.
- When false or not used, it will create an optimized build of your toolkit.

## Configuration

Fabricator Builder needs a configuration in order to work, so it knows about your files.
The following parameters are expected:

- **dest**, the output directory for the optimized build.
- **[package](data#package-file)**, path to your `package.json` file.  
<small>*It's name and version will be used for the page titles.*</small>
- **docs**, glob to your doc files.  
<small>*markdown files with toolkit-wide documentation (e.g. usage guidelines, branding, tone).*</small>
- **[materials](materials)**, glob to your materials.  
<small>*Individual pieces of UI. Each one is registered as a Handlebars partial for rapid prototyping.*</small>
- **[templates](rapid-prototyping)**, glob to your remplates.  
<small>*Full pages composed of materials, shown on their own page.*</small>
- **[data](data)**, glob to your data yml and/or json files.  
<small>*Can be fed into materials and templates.*</small>
- **[samples](rapid-prototyping#working-with-resources)**, glob to your samples.  
<small>*Can be any mock resource you want to use in your templates as an example.*</small>
- **analyze**, glob to your scripts to analyze with jscs and jshint.  
<small>*Know that jscs can take a while to complete!*</small>
- **jscsrc**, path to your jscsrc file, to check code styling.  
<small>***If not provided, Fabricator Builder will use its own.***</small>
- **jshintrc**, path to your jshintrc file, to check code errors.  
<small>***If not provided, Fabricator Builder will use its own.***</small>
- **useWebpack**, if you want to use webpack for building your scripts.
- **[scripts](stylesheets-and-javascript)**, object defining the output toolkit scripts.  
<small>*Each key will result in a file composed of its glob value.*</small>
- **[fonts](rapid-prototyping#working-with-resources)**, glob to your fonts.
- **[icons](rapid-prototyping#working-with-resources)**, glob to your icons.
- **[images](rapid-prototyping#working-with-resources)**, glob to your images.
- **[styles](stylesheets-and-javascript)**, object defining the output toolkit styles.  
<small>*Each key will result in a file composed of its glob value.*</small>
- **[toolkitConfig](data#toolkit-config-file)**, path to your toolkitConfig file.  
<small>*It's data will be available in your materials and templates to use.*</small>  
<small>*It's data will replace placeholders in your sass files: `/* key */` >> `key: value !default;`.*</small>
- **tslint**, path to your tslint file, to check code styling of TypeScript files.  
<small>***If not provided, Fabricator Builder will use its own.***</small>
- **typescript**, if provided, a component library will be build, for easy consumption.  
    - **dest**, the output directory for the built components.  
    - **comp**, glob to the location of the TypeScript components.  

## Views

Fabricator Builder builds a toolkit with the following views, which are linked from the menu:

- **Home**, which lists the different script and styling files that came out of your toolkit. 
These are the ones defined in the configuration. It also have a short description about the toolkit.
- **Docs**, where all your documentation is being added.
- **Atoms**, one page with all your atoms.
- **Molecules**, one page with all your molecules.
- **Organisms**, one page with all your organisms.
- **Templates**, which lists all your templates with their description.
The name is a link to the actual template page, which opens in a new tab.

## Controls

You can toggle the visibility of notes and code snippets. The menu provides toggles for the whole page, while each 
material has its own buttons to toggle its notes and code snippet separately.

[[/images/toggles.png]]
