# DATA

> How to feed data into your toolkit materials and prototypes

Sometimes it is helpful to decouple page data from materials and layouts.

## Data files

Data can be stored in JSON or YML files, and their glob is setup in the 
[configuration](working-with-fabricator#configuration).

Data within these files is accessed using dot notation. For example, given `home.yml`:

```yaml
links:
    About Us:
        - About Us
        - Careers
        - Media Center
        - Legal
```

Data could be used in a view as:

```html
{{#each  home.links}}
  {{#each this}}
    <a href="#">{{this}}</a>
  {{/each}}
{{/each}}
```

And would output:

```html
<a href="#">About Us</a>
<a href="#">Careers</a>
<a href="#">Media Center</a>
<a href="#">Legal</a>
```

## Material Front-matter

Data can also be stored as front-matter in a template or material.

Example material `src/materials/components/welcome.hbs`:

```html

---
greeting: Hello
---

<div class="welcome">{{greeting}}, World!</div>

```

Output:

```html
<div class="welcome">Hello, World!</div>
```

## Toolkit Config file

Your `toolkitConfig.json` file will also be added to the data available to your materials and templates. You can access
it through `{{toolkitConfig.property}}`


## Package file

Also your `package.json` file, defined in the [configuration](configuration) will be added as data for you to use.
Fabricator Builder itself will use it's name and version to construct the page title.

## Context

Each view is templated with a unique context (data model) assembled from material data, front-matter, and data files.
Fabricator scrapes the files in your toolkit and builds these data models on the fly. They only exist during the actual
assemble and are never written to disk.

## Reserved words
 
There are a handful of predefined context properties. You should avoid over-riding these properties.

#### {{BASEURL}}

Used when building links in nested views:

```html
<link rel="stylesheet" href="{{baseurl}}/assets/toolkit/toolkit.css">
```
