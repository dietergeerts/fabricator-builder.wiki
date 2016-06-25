# RAPID PROTOTYPING

> How to use Fabricator Builder to quickly build new templates

Fabricator's [assembly engine](https://github.com/fbrctr/fabricator-assemble) is a powerful templating engine built on
top of [Handlebars.js](http://handlebarsjs.com/). It helps you compose new materials and prototypical pages with very
little friction.

## Templates

Example:

```html

---
title: Document Name
name: World
---

<h1>{{home.greeting}}, {{name}}!</h1>

{{> button}}
```

This outputs a template page with the default layout. *Currently, there is no possibility to use a custom layout.*

The front-matter block at the top provides context to the template.

Context is also piped in from [data files](data), and your [toolkitConfig file](data#toolkit-config-file).
In this example, `{{home.greeting}}` refers to the `greeting` property in `home.json`.

## Working with resources

If you want to include some resources in your html directly, you can. To see which paths you need to use, you can check
out the [toolkit output structure](stylesheets-and-javascript#toolkit-output-structure).
