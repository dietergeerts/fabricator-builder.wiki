An in-depth look into how Fabricator works and an explanation of some if its more advanced features.

## Directories
All of your work is done inside of the `src` directory. Inside you'll find two directories:

```
└── src
    ├── fabricator
    └── toolkit
```

The `fabricator` directory contains the little bit of JavaScript and CSS required to generate your Fabricator site. You should have little need to touch these files.

The `toolkit` directory is the place you'll create your toolkit.

## Views, partial views
How to add views (pages). How partials work.

How to modify the menu.

## f.js f.css
Minimally invasive

## Gulp
How it works.

Commands


## Helper classes
In the "form" example, you'll notice an extra tidbit in the "button" helper:

`{{button "helper-class"}}`

That second parameter is a list of class names that you can tack on to the component. This is very useful when using [OOCSS](http://oocss.org/).

Check out the code preview and see that the "helper-class" was added to the button.




