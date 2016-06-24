# WORKING WITH FABRICATOR BUILDER

> A look at how Fabricator Builder is setup and an explanation of some of it's features.

## Running and Building

Fabricator Builder can be run in your gulp task like so:

```javascript
var fabricatorBuilder = require('fabricator-builder');
var gulp              = require('gulp');

gulp.task('default', function () {
    fabricatorBuilder(require('./fabricatorConfig'));
});
```

##### The `--dev` parameter

Fabricator Builder will run differently depending on this parameter (given with your npm task):

- When used, it will build, serve and watch for changes, so you can develop easily.
- When not used, it will create an optimized build of your toolkit.

## Configuration

Fabricator Builder needs a configuration in order to work, so it knows about your files.
The following parameters are expected:

- **dest**, the output directory for the optimized build.
- **package**, path to your `package.json` file.  
<small>*It's name and version will be used for the page titles.*</small>
- **docs**, glob to your doc files.  
<small>*markdown files with toolkit-wide documentation (e.g. usage guidelines, branding, tone).*</small>
- **[materials](materials)**, glob to your materials.  
<small>*Individual pieces of UI. Each one is registered as a Handlebars partial for rapid prototyping.*</small>
- **templates**, glob to your remplates.  
<small>*Full pages composed of materials, shown on their own page.*</small>
- **data**, glob to your data yml and/or json files.  
<small>*Can be fed into materials and templates.*</small>
- **samples**, glob to your samples.  
<small>*Can be any mock resource you want to use in your templates as an example.*</small>
- **jscsrc**, path to your jscsrc file, to check code styling.  
<small>***If not provided, Fabricator Builder will use its own.***</small>
- **jshintrc**, path to your jshintrc file, to check code errors.  
<small>***If not provided, Fabricator Builder will use its own.***</small>
- **scripts**, object defining the output toolkit scripts.  
<small>*Each key will result in a file composed of its glob value.*</small>
- **fonts**, glob to your fonts.
- **images**, glob to your images.
- **styles**, object defining the output toolkit styles.  
<small>*Each key will result in a file composed of its glob value.*</small>
- **toolkitConfig**, path to your toolkitConfig file.  
<small>*It's data will be available in your materials and templates to use.*</small>  
<small>*It's data will replace placeholders in your sass files: `/* key */` >> `key: value !default;`.*</small>

# Views

Fabricator Builder builds a toolkit with the following views, which are linked from the menu:

- **Home**, which lists the different script and styling files that came out of your toolkit. 
These are the ones defined in the configuration. It also have a short description about the toolkit.
- **Docs**, where all your documentation is being added.
- **Atoms**, one page with all your atoms.
- **Molecules**, one page with all your molecules.
- **Organisms**, one page with all your organisms.
- **Templates**, which lists all your templates with their description.
The name is a link to the actual template page, which opens in a new tab.

# Controls

You can toggle the visibility of notes and code snippets. The menu provides toggles for the whole page, while each 
material has its own buttons to toggle its notes and code snippets separately.

<img src="https://github.com/dietergeerts/fabricator-builder/wiki/blob/master/images/toggle-single.png">
