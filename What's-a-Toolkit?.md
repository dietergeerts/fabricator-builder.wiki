An explanation of the "toolkit" approach to building websites, and how Fabricator is used to make killer toolkits.

## Style guide vs toolkit

Website style guides have evolved over the years, starting as an outreach of the tradition (print) branding style guides, and maturing into great examples of how a brand should be look and feel on the web. [Starbucks](http://www.starbucks.com/static/reference/styleguide/), [Yelp](http://www.yelp.com/styleguide), [Salesforce](http://sfdc-styleguide.herokuapp.com/), [Code For America](http://style.codeforamerica.org), and [Google's Material Design](http://www.google.com/design/spec/material-design/) have some of the best web style guides around.

A toolkit is more focused on *code* - specifically the modularity of website components. Toolkits break down websites into small, repeatable components, then use those components to build an infinite number of layouts. [Twitter Bootstrap](http://getbootstrap.com/), [Topcoat](http://topcoat.io/topcoat/), and [Zurb's Foundation](http://foundation.zurb.com/) are popular toolkits.

Both are great and can be extremely useful. Fabricator gives you a way to combine both concepts into one product.

When you work with Fabricator, you develop a brand's look and feel on the web, while also producing a code toolkit that you'll use when building their digital properties.

## Documentation

In order for a toolkit to be useful, it needs to be documented. Modularity is designed to scale, but it is also designed to be fast. The ramp-up time for a developer on your project should be as quick as possible, and *useful* documentation helps you achieve that.

Fabricator aims to reduce the amount of friction incurred while documenting code. Much of the process is done for you. The markup used for each component and structure is displayed beneath the item itself. Behind the scenes, the *same snippet* of code is used for both.

For all other documentation needs - like CSS architecture or APIs - Fabricator offers "Documentation" page, which is a rendering of each markdown document in the `src/toolkit/documetation` folder.

## Nomenclature

In an effort to reduce complexity, Fabricator uses two terms to describe elements on the front-end: *component* and *structure*.

A **component** is the smallest unit of design or pattern.

You combine components to form **structures**.

Every part of a website can be broken down into these units.

## Prototyping (templates)

Prototyping is useful for quickly exploring new ideas or showing concepts. They can be anything from element collages to explicit page layouts.

With Fabricator, prototyping is more *useful*, since prototypes are built using the components and structures of you toolkit.

Fabricator's prototyping model also encourages iterative - or compounding - development in the browser. A prototype can start at a low fidelity, and as the style/functionality of each component/structure matures, so does your prototype.

This process means that you can also easily use Fabricator templates in an early UX wireframing phase, then work those wireframes into the real, usable code for your site.

## Distribution
At [Resource](http://resource.com), we've found that deploying a toolkit to a CDN is a good approach.