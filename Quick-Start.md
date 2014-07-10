A walkthrough for creating your first toolkit.

## 0. Install Dependencies

Fabricator requires [node.js](http://nodejs.org/) and [gulp.js](https://github.com/gulpjs/gulp/blob/master/docs/getting-started.md#1-install-gulp-globally). Ensure that you've got both installed before proceeding.

## 1. Download

Start by grabbing a copy of the latest Fabricator release:

### <a href="https://github.com/resource/fabricator/archive/master.zip">Download Your Fabricator</a>

## 2. Start a development environment

Navigate to the Fabricator you just downloaded:

`$ cd to/your/fabricator`

Fire up the development server by running: `npm run dev`.

This command is executes `npm install && gulp dev`. On first run, this step can take a few minutes. Running `npm install` and `gulp dev` together makes collaborating with other developers easier - new and updated packages are always accounted for.

After the packages are installed and the server fires up, you are live! Check it out:

[http://localhost:9000](http://localhost:9000)

Every time you add/remove/modify a file in the project, this page is automatically refreshed.

## 3. Working with *components* and *structures*

Out of the box, Fabricator comes with a minimal set of components and structures. They are meant to serve as a starting point for your toolkit since most websites contain these patterns. 

With Fabricator, you can add as many components and build as many structures as you want. 

### 3.1 Working with *components*

Start by opening the "button" component in your favorite editor (`src/toolkit/components/button.html`).

You want your button to say something more interesting than "Submit". Change the "Submit" text to something else, like *"Add item"*. Hit save and flip back over to your browser, and see that the button was updated.

Toggle the code preview by pressing the `</>` icon. See that the code snippet was updated as well. This is because its the same code!

### 3.2 Working with *structures*

Now open the "form" structure (`src/toolkit/structures/form.html`).

You'll notice that we're using [Handlebars](http://handlebarsjs.com/) to do some basic templating.

Within a structure, you can include any component as a [custom helper](http://handlebarsjs.com/#helpers). See that the `text-input.html` component is included by using `{{text-input}}`.

Whenever a change is made to the `text-input.html` file, the change is reflected in every instance of that component.

Try it out with your "button" component. Change the text again to something else, like *"Press me"*. Flip over to your browser and see that the component was updated on the component page and on the structures page.

## 4. Add style (Sass)

Now that your button has some more engaging text, we're ready to add some style.

Under `src/toolkit/assets/styles`, create a new directory called `components` and add a file called `_button.scss`.

Import this file into the main `toolkit.scss`. 

```css
@import "components/button";
```

Add the following styles to `_button.scss`: 

```css
.button {
    padding: 6px 12px;
    border: 1px solid transparent;
    border-radius: 4px;
    background-color: #d9534f;
    background-image: none;
    color: #fff;
    vertical-align: middle;
    text-align: center;
    white-space: nowrap;
    font-weight: 400;
    font-size: 14px;
    line-height: 1.42857143;
    cursor: pointer;
}
```

Hit save and check out the results. Wicked!

## 5. Add functionality (JavaScript)

Your button is looking good; now time to make it *do* something.

Fabricator comes with [Browserify](http://browserify.org/). We've found that it provides one of the best ways to organize toolkits.

In your editor, navigate to `src/toolkit/assets/scripts` and add a new folder/file `components/button.js`.

Make your button give an alert by adding the following code to `button.js`:

```javascript
var button = {
    sayHi: function () {
        document.querySelectorAll(".button")[0].addEventListener("click", function () {
            alert("Hi!");
        });
    }
};

module.exports = button;
```

Then include your new module in the main `toolkit.js`:

```javascript
var button = require("./components/button");

button.sayHi();
```

Now when you press your button, it should say "Hi!" back to you.


## 6. Build a prototype

You can now include your fully-functional button in a *prototype*. 

Open up `src/toolkit/prototypes/home.html` and you'll notice that in addition to the "paragraph" component, we also have the "form" structure included using the same Handlebars helper syntax.

Let's change our prototype a little bit. Instead of a paragraph, we want an unordered list. We also want to add some radio inputs to the form. Update the `home.html` prototype:

```markup
<h1>Home Page Prototype</h1>

{{list-ordered}}

<div>
    {{radio}}
    {{form}}
</div>
```

Note that you can use any component or structure in your prototypes. This is extremely useful when rapidly prototyping page templates. Your components/structures are infinitely reusable!

## Build for production release

Once you're satisfied with your toolkit, you're ready to build.

Simply run the `prod` script to build for production:

```shell
$ npm run prod
```

This will compile, compress, and optimize your toolkit assets.

Your toolkit is in `public/toolkit`. The core of the toolkit is `toolkit.css` and `toolkit.js`. Include these two files your project, and you're good to go!

You'll also get the compiled, static documentation site. You can deploy the contents of `public` to any server and use it as a reference when building your digital properties.