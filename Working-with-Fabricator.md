An in-depth look into how Fabricator works and an explanation of some if its more advanced features.

## Directories

All of your work is done inside of the `src` directory. Inside you'll find two directories:

```
└── src
    ├── fabricator
    └── toolkit
```

The `fabricator` directory contains the little bit of JavaScript and CSS required to generate your Fabricator site. You should have little need to touch these files.

The `toolkit` directory is the place you'll create your toolkit. Here's what it looks like:

```
└── toolkit
    ├── assets
    │   ├── scripts
    │   └── styles
    ├── components
    ├── documentation
    ├── templates
    ├── structures
    └── views
```

`assets` contains the JavaScript, Sass, images, etc for your toolkit. This is where the bulk of your development happens.

### Components, Structures, Templates

`component`, `structures`, and `templates` contain html files that are essentially *snippets* of markup. These snippets get compiled (via Handlebars) and renders on their respective pages. These are referred to as "materials".

You can add/remove `.html` files in these directories and they will be automatically taken care of -  no need to keep track.

### Adding new "materials"

Sometimes the deisgn language of your site will require more depth than "components" and "structures". You can add new "materials" to your taxonomy using the following steps:

1. Create a directory for the html snippets: `src/toolkit/{new-material-name}`.
2. Add the new name to the `materials` array in the `gulpfile.js` config object.
3. Add item links to the `src/toolkit/views/partials/menu.html` menu partial.

### Views, Partial Views

`views/partials` are html files that are treated as Handlebars partials. The are compiled at runtime and can be accessed within any view using the Handlbars partial syntax: `{{> partial-name}}`. Fabricator comes with three partials out of the box: intro, outro, and menu.

`views` contains root-level pages. For instance, `views/components.html` is accessed at [http://localhost:9000/components.html](http://localhost:9000/components.html). You can add any view you want, and access it in a similar fashion. This allows you to make your Fabricator documentation site best fit your needs.

## f.js and f.css
`f.js` and `f.css` - or before compilation, `fabricator.js` and `fabricator.scss` - are the two files that provide basic functionality and styling for the Fabricator site. They are intentionally minimal as to not conflict with anything in your toolkit.

You shouldn't need to modify these files, but if you find the need to, don't sweat - they are included in the compilation tasks just like your toolkit files. Changes are automatically reflected.

## Controls

**Toggling**

You can toggle visibility on elements such as _code snippets_ and _details_.

The controls in the main menu allow you to toggle each type globally

![Controls](http://resource.github.io/fabricator/screenshots/controls.png)

You can toggle an individual item's code snippet by pressing the code toggle for that item:

![Code toggle](http://resource.github.io/fabricator/screenshots/control.png)


**Adding toggles to elements**

If you wish to add a toggle hook to an element, simply add a `data-toggle` attribute to that element.

e.g.

```markup
<div data-toggle="details">Some item details</div>
<div data-toggle="code">Some item code</div>
```

## Themes

Fabricator comes with two themes out-of-the-box: `dark` and `light`. By default the `light` theme is enabled.

To switch themes, change the `$theme` variables in `src/fabricator/styles/partials/_varables.scss`. The options are `$theme-light` or `$theme-dark`.

## Color chips

You can use the built-in color chip utility to display branding colors, typically on the "Overview" page.

There are two types: normal (default) and primary.

```
<div class="f-color-chip">
	<div class="f-color-chip__name">orange</div>
	<div class="f-color-chip__color">#f37042</div>
</div>

<div class="f-color-chip f-color-chip--primary">
	<div class="f-color-chip__name">Dark</div>
	<div class="f-color-chip__color">#203040</div>
</div>
```

## Gulp

Fabricator uses [Gulp](http://gulpjs.com) as build system.

You may need to make modifications to `gulpfile.js` in order to suite your needs. Have at it!

There are two main gulp tasks: `gulp dev` and `gulp`. The "default" `gulp` task performs css and js optimizations. The `dev` task compiles an un-optimized build and starts a live-reload environment at [http://localhost:9000](http://localhost:9000).

It is recommended that you use `npm run dev` and `npm run prod` since it takes fetches new/updated dependencies as well; better for multi-developer teams.

## Upgrading to Sass 3.3.x

Fabricator uses [LibSass](https://github.com/hcatlin/libsass), which does not yet have the latest features of Sass 3.3. You can follow these steps to update to [gulp-ruby-sass](https://www.npmjs.org/package/gulp-ruby-sass) in order to use Sass 3.3:

1. Run the following command: `npm install --save-dev gulp-ruby-sass && npm uninstall --save-dev gulp-sass`
2. Change the sass module require directive to `var sass = require("gulp-ruby-sass");`.
3. Remove the `errLogToConsole: true` option from the `sass()` tasks.

## Helper classes

In the "form" example, you'll notice an extra tidbit in the "button" helper:

`{{button "helper-class"}}`

That second parameter is a list of class names that you can tack on to the component. This is very useful when using [OOCSS](http://oocss.org/).

Check out the code preview and see that the "helper-class" was added to the button.
