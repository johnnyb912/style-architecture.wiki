Goal: Create simple, maintainable stylesheets

## Spacing
* Four (4) spaces for indents, no tabs
* Put spaces after : in property declarations
* Put spaces before { in rule declarations
* One (1) empty line between closely related rulesets.
* Put line breaks between rulesets
* Place closing brace of declaration blocks on a new line

```
#!scss
.Button {
    @include transition(all .5s ease);
    
    width: auto;
    height: auto;

    background-color: $color-primary;
    border: 1px solid $color-gray5;
    border-radius: $border-radius-large;
    
    &:hover {
        background: $color-secondary;
    }
}
```

## Formatting
* Ideally, 80-characters wide lines
  * Allowing multiple files open side by side without overlap
  * Provides a comfortable line length for comments
* List related properties together
* Use short hex color codes `#000` or `rgba()`
* Combine values where possible
  * `margin: 12px 24px;` not `margin: 12px 24px 12px 24px;`
* Avoid specifying units for zero values
  * `margin: 0;` instead of `margin: 0px;`
* Limit use of shorthand declarations to instances where you must explicitly set all the available values

```
#!scss
// Good
.Component {
    border: 1px solid $color-primary;
    border-radius: $border-radius-large;
    
    margin: 12px 24px;
    padding-top: 24px;
    padding-bottom: 12px;
}

// Bad
.Component {
    border-top: 1px solid $color-primary;
    border-bottom: 1px solid $color-primary;
    border-right: 1px solid $color-primary;
    border-left: 1px solid $color-primary;
    border-radius: $border-radius-large;
    
    margin: 12px 24px;
    padding: 24px 0 12px; // unless explicitly setting right and left padding to 0
}
```
* Prefer rem or px over em for font-size because they offer better control over text with the threat of compounding values
* Unit-less line-height is preferred because it does not inherit a percentage value of its parent element, but instead is based on a multiplier of the font-size
  * `line-height: 1.4;`

## Writing Selectors

* Use Pascal Case:  
    * The practice of writing compound words or phrases such that each word or abbreviation begins with a capital letter.
    * `.Table`, `.DatePicker`
* Follow the BEM methodology:  
    * Blocks are written in Pascal case without spaces: 
        * `.Table`
    * Elements use their block name as the namespace with the element name delimited by a double underscore: 
        * `.Table__Header`, `.Table__Body`
    * Modifiers are written in lower camel case and use their block and element (if applicable) names as the namespace, delimited by double hyphens: 
        * `.Table--responsive`, `.Table__Header--large`
* Although not required by the language, use single quotes `'` around strings such as background-images and font-family names. 
    * This keeps things consistent with other languages, like JavaScript, helps with syntax highlighting and readability and there is no valid reason not to quote strings.
    * `background-image: url('images/sprite.png');`
* Use simple class names for states that will toggle on and off through the javascript 
    * Longer and more specific names can be prone to change which can lead to names changing in one place but not another. 
    * `.Active`, `.Ready`, `.Selected`
* Use an Icon Element (`<i>`) instead of a `<span>` tag. This is a more semantic approach and makes it easier to identify where icons are in HTML
    * `<i class=“Icon Icon__User”></i>`
    * `.Icon { icon font declaration or SVG rules }`
    
### Use Separate classes (or id's) for JavaScript

Don't use the same class to add styles and target with JavaScript. It's best to keep classes dedicated to one purpose. This helps keep code modular and prevents changes to one part of the application inadvertently breaking unrelated parts downstream. Use a Pascal Case BEM selector for anything that goes into a stylesheet. This includes classes that might be added via JavaScript (`.Active`, `.Selected`). If you need to target an HTML element with JavaScript, use a unique ID or a separate, lowercase and dash separated class name. 

HTML:

```
#!html
<div class="Slider__Item" id="slider-item">Content</div>
```

Scss:

```
#!scss
.Slider {
    &__Item {
        display: block;
    }
}
```

JavaScript:

```
#!javascript
var item = document.getElementById('slider-item');
```

* Prefer ID's for targeting an HTML element with JavaScript, when possible
* Use lowercase, dash separated naming convention

## BEM 

While BEM Syntax can be awkward when you first start using it, the benefits of using it far outweigh the verbosity. The naming convention follows this pattern:

```
#!css
.Block {}
.Block__Element {}
.Block--Modifier {}
.Block__Element--Modifier {}
```

* .Block represents the higher level of an abstraction or component.
* .Block__Element represents a descendent of .Block that helps form .Block as a whole.
* .Block--Modifier or .Block__Element--Modifier represents a different version of .Block or .Block__Element.

### Be careful with nesting

The point of BEM is to tell other developers more about what a piece of markup is doing from its name alone. By reading some HTML with some classes in, you can see how the chunks are related. It is very easy to go overboard and make things much more complicated than necessary. As a general rule, avoid nesting beyond four levels, including pseudo classes/elements. It doesn’t really serve a purpose and it over complicates your CSS. There’s no need to resemble nesting in entity names. DOM structure is enough for that. Nesting may change in the future and the best way to avoid renaming things while refactoring is to name them properly from the very beginning.  

In case you really need to resemble nesting in the name, consider doing it with a longer name for an element:

```
#!css
.Block__Element-Subelement {}
```

Do not use HTML tags as selectors. Styles should be applied to meaningful class names.

```
#!scss
// Good
.Patient {
    &__RelativeList {
        position: relative;
    }
}

// Bad
.Patient {
    ul {
        position: relative;
    }
}
```

The first bit of code will compile to `.Patient__RelativeList` but the second will compile to `.Patient ul` which will have a higher specificity and be harder to overrule later on. 

Since heavily nested block elements can lead to extremely long class names it's best to only use descendants where it matters. You're selectors do not need to step through each layer of the DOM. For example:

```
#!scss
// Bad
.Person {}
.Person__Head {}
.Person__Head__Face {}
.Person__Head__Face__Eye {}
.Person__Head__Face__Eye__Pupil {}

// Bad
<div class="Patient">
    <ul class="Patient__RelativesList">
        <li class="Patient__RelativesList__Item">
            <span class="Patient__RelativesList__Item__Name">John Smith</span>
            <span> - Father</span>
        </li>
    </ul>
</div>
```

Listing out all the parent elements in a class name isn't necessary in this example as there are no similar classes under the same parent. This is terribly verbose and also forces a DOM structure upon us; it is very inflexible. Instead we should write:

```
#!scss
// Good
.Person {}
.Person__Head {}
.Person__Face {}
.Person__Eye {}
.Person__Eye__Pupil {}

// Good
<div class="Patient">
    <ul class="Patient__RelativesList">
        <li class="Patient__Relative">
            <span class="Patient__Name">John Smith</span>
            <span> - Father</span>
        </li>
    </ul>
</div>
```

This is much more terse; it doesn't force any DOM structure upon us, and we can visually indent rulesets to show us an implied DOM structure.

## Images and CSS Sprites

CSS sprites provide the ability to pack multiple images into a single file. With sprites, several images are loaded with a single HTTP request. It's the same theory and reasoning behind minifying and concatenating our CSS and JavaScript files. To use the sprite, you set the same `background-image` on several CSS classes and set the background position and dimensions of the individual classes to display a single portion of the sprite. An example:

```
#!css
.Icon__User,
.Icon__Settings,
.Icon__Help {
    background-image: url('images/icons.png');
    background-repeat: no-repeat;
}

.Icon__User {
    width: 18px
    height: 20px;
    background-position: 0px 0px;
}

.Icon__Settings {
    width: 20px
    height: 20px;
    background-position: 0px -20px;
}

.Icon__Help {
    width: 16px
    height: 20px;
    background-position: 0px -40px;
}
```

When you have more than a few images, it can become a job in itself to maintain the sprite image and css files by hand. Luckily, we don't have to. We use a tool called [Spritesmith](https://github.com/Ensighten/spritesmith) that runs during the build process. Place all your individual images, in `png` or `jpg` format, into the `app/content/images/sprite` folder. Spritesmith will combine all the images in that folder and output a `sprite.png` file in `.dist/images`. And that takes care of your images.

So, how do you use this in your stylesheets? When Spritesmith creates the combined sprite image, it also creates a stylesheet with the width, height and position of each image. Spritesmith can output just about any type of stylesheet. We prefer Sass and Spritesmith happily obliges. The output `_sprite.scss` file contains two main pieces: a set of variables and a couple mixins. I won't go into detail on the mixins since they are only used by `_sprite.scss` and we never actually touch that file. 

The SCSS variables contain information about the icon's compiled state, stored under its original file name, all lowercase with hyphens, following our variable naming convention. The name you give your images is important. Since this is an automated process, make sure your images are named properly. `icon-user.png` will output a predictable variable name. `ICON_userSettings.png` will not. That image will produce `-i-c-o-n-user-settings` as it's variable, replacing all uppercase letters with a lowercase preceded by a dash. 

If I add an image named `icon-user.png` to `app/content/images/sprite`, Spritesmith will output the following Sass:

```
#!SCSS
$icon-user-name: 'icon-user';
$icon-user-x: 852px;
$icon-user-y: 410px;
$icon-user-offset-x: -852px;
$icon-user-offset-y: -410px;
$icon-user-width: 11px;
$icon-user-height: 15px;
$icon-user-total-width: 866px;
$icon-user-total-height: 653px;
$icon-user-image: 'images/sprite.png';
$icon-user: (852px, 410px, -852px, -410px, 11px, 15px, 866px, 653px, 'images/sprite.png', 'icon-user', );
```

Most of this is used by the mixins contained in the Spritesmith Sass file and won't matter in the applications Sass files. The only piece that we need to know is the variable name on the last line in the example, `$icon-user`. Notice how similar the variable name is to the file name? Just drop the extension and prepend a $. That's why the image name is important.

Finally, to use the image in the application, all you need to do is call the `sprite` mixin with you images' variable name:

```
#!SCSS
.Icon {
    // A few properties that apply to all icons
    background-repeat: no-repeat;
    display: block;
    margin: 0 auto;

    &__User {
        // the call to the sprite mixin to include the 
        // icon-user.png specific properties
        @include sprite($icon-user);
    }
}
```

All other images should be placed in the `app/content/images` directory. The build process will apply some compression to them using [Imagemin](https://www.npmjs.com/package/imagemin) and copy them to the build directory.

## SVG

SVG is an image format for vector graphics. It literally means Scalable Vector Graphics. Basically, what you work with in Adobe Illustrator. You can use SVG on the web pretty easily, but there is plenty you should know. SVG files offer small file sizes that compress well. They scale to any size without losing clarity. You don't need a separate image file for retina displays. And they offer design controls like interactivity and filters that you don't get with raster images.

How you export and save an SVG is important. The screenshot below shows a good base for the export options provided by Adobe Illustrator.

![svg-export-options.png](https://bitbucket.org/repo/o9n5j9/images/186702976-svg-export-options.png)

* Styling: Inline Style. For simple, single color SVG's I recommend editing the exported SVG code to remove the styles completely and apply them through CSS.
* Font: Convert to Outlines
* Images: Preserve
* Object IDs: Minimal
* Decimal: 2
* Minify: Yes (checked)
* Responsive: No (unchecked)

There are many different ways of working with SVG files in HTML and CSS. Each have their own advantages and disadvantages. 

### Using SVG as a background-image

```
#!html
<a href="/" class="Logo">
    Company Name
</a>
```

```
#!css
.Logo {
    width: 100px;
    height: 82px;

    background: url(logo.svg);
    background-size: 100px 82px;
    display: block;
    text-indent: -9999px;
}
```

Set the SVG as the background and set the width and height. Use the same width and height for the `background-size`, or use a keyword, like `contain` to make sure the full SVG will be shown in the containing element.

The disadvantage with the `background-image` approach is that you don't get control over the innards of the SVG.

### Using an SVG Icon System

```
<svg xmlns="http://www.w3.org/2000/svg" style="display: none;">
    <symbol id="logo" viewBox="200 0 180 792">
        <title>Company Logo</title>
        <desc>Company description</desc>
        <!-- <path>s and whatever other shapes in here -->  
    </symbol>

    <symbol id="shape-icon-2" viewBox="0 26 100 48">
        <title>Icon title</title>
        <desc>Icon description</desc>
        <!-- <path>s and whatever other shapes in here -->  
    </symbol>
</svg>
```

```
<svg class="Icon">
    <use xlink:href="#logo" />
</svg>

<svg class="Icon">
    <use xlink:href="#shape-icon-2" />
</svg>
```

SVG icons can be combined into an icon system or store similar to creating a spritesheet out of png and jpg images. Each individual SVG can be wrapped in a `<symbol>` inside one SVG file. Each symbol gets an `id` that can be used in the HTML to reference a particular SVG icon. Note that the viewBox is defined for each icon as you're defining it as opposed to when you're using it. You can add `<title>` and `<desc>` tags in the symbol as well, meaning the accessibility stuff is baked in as you use it.

Currently, the recommendation is to include the SVG store inline in your HTML at the top of `<body>` tag. This provides the best all around browser support. IE does not support linking to an external SVG resource through the `<use>` tag. However, this has been fixed in Edge.

## Commenting

Documenting code is important – if you’re working in a team, it allows colleagues who perhaps weren’t involved in the original development to see what goes where, and even if you’re lone wolf-ing it, it always helps to have a reminder of what a piece of code does. Writing CSS selectors that follow the BEM naming convention helps alleviate a lot of the problems with random selector names, which removes the necessity of having to comment every selector. But there are always times where we need to add a style to deal with a browser quirk, or get something to line up in IE8. And those are the times we should add comments.

CSS comments start with `/*` and end with `*/`, whether it's a single or multi line comment. Everything between the indicators will be commented out and ignored by the browser.

```
#!css
/*
 * IE8 and below don't support inline-block on natively block elements
 * Triggering hasLayout in IE with zoom: 1
 * and setting it to display: inline will make it display as inline-block
 * The * before the second display hides it from all non IE browsers
*/
.Hack__Inline {
    display: inline-block;
    zoom: 1;
    *display: inline;
}

body {
    font-size: 62.5%; /* 1em = 10px */
}
```

## Preprocessors

Preprocessors produce CSS that works in all browsers. They are languages written for the sole purpose of adding cool, inventive features to CSS without breaking browser compatibility. They do this by compiling the code we write into regular CSS that can be used in any browser. Some of these features include variables, nesting, mixins and functions.  

We prefer using Sass, in it's .scss format, for our applications due to it's shallow learning curve, use of variables, mixins and extends and use of logic and loops (if/then/else, for, each, etc.). The guidelines below are written with Sass, but apply to all preprocessors.

### Property Order

* List `@extends` first, then regular styles, then `@includes`, then nested pseudo classes/elements, then nested selectors

```
#!scss
.Component {
    @extend %module;

    background: $grey;

    @include transition(all .5s ease);

    &:hover {
        background: $darkBlue;
    }

    &::before {
        content: "*";
        display: block;
    }

    &__Header {
        color: $white;
    }
}
```

### Variables

Variable allow us to reuse values without having to copy them over and over again. Most importantly, they make updating a value very easy. A new variable should be created only when all of the following criteria are met:

* The value is repeated at least twice
* The value is likely to be updated at least once
* All occurrences of the value are tied to the variable

#### Naming Variables

* Write variable names in all lowercase, with dashes in place of spaces
    * `$font-size-base: 14px`
* Give variable names a context appropriate namespace so they won't overlap. 
    * Block specific properties should have the block in the name
        * `$navigation-height`
    * Put the property the variable targets in the name
        * `$patient-list-left-padding: 40px;`

#### Global Variables

* For colors, fonts, etc., prefix the variable name with the property it targets
    * `$color-black: #000;`
    * `$font-bold: 'OpenSans--bold', sans-serif`
    * This makes searching the code base for all instances of a variable easier
* For numbers, create sets of variables that target properties
    * `$font-size-*`, `$border-radius-*`, `$break-point-*`, etc.
    * This allows related properties to use the same values, keeping consistency throughout the application and allowing quick updates and adjustment

```
#!scss
// Font Sizes
$font-size-base: 14px;
$font-size-small: 9px;
$font-size-large: 18px;
$font-size-xlarge: 36px;

// Header Font Sizes
$font-size-h1: 30px;
$font-size-h2: 28px;
$font-size-h3: 26px;
$font-size-h4: 22px;

// Border Radius
$border-radius-base: $xsmall;
$border-radius-large: $small;
$border-radius-small: $border-radius-base / 2;

// Break Points
$break-xsmall: 480px;
$break-small: 768px;
$break-medium: 992px;
$break-large: 1200px;
```

### Mixins

Mixins are one of the most used and most powerful features of Sass. They are the key to reusability and keeping stylesheets DRY. Mixins allow you to define reusable styles and can take arguments, like functions, and perform actions on those arguments.

Always include a comment block before the mixin, describing the purpose of the mixin and any arguments it takes. Treat them just like function in JavaScript.

Here is a simple mixin example:

```
#!scss
/// Helper to size an element
/// @param {Length} $width
/// @param {Length} $height
@mixin size($width, $height: $width) {
    width: $width;
    height: $height;
}

// In your Sass file
.Logo {
    @include width(120px, 40px);
}

.Icon {
    @include width(16px);
}

// CSS output
.Logo {
    width: 120px;
    height: 40px;
}

.Icon {
    width: 16px;
    height: 16px;
}
```

Here, we define a mixin called `size` that takes up to two arguments. The output of the mixin is the width and height properties set to the values of the arguments. The first argument, `$width`, is required. The second, `$height`, is optional, indicated by the colon (`:`) and value after it. In this case, if the height is not specified, it will default to the same value as the width resulting in the element sized to a square.

#### Argument-less Mixins

Any group of CSS properties that always appear together can be used to create a mixin. When using an argument-less mixin, it is safe to omit the parentheses when calling them with the `@include` keyword. The [micro-clearfix hack]() is a good use case for this kind of mixin:

```
#!scss
/// Helper to clear inner floats
/// @author Nicolas Gallagher
/// @link http://nicolasgallagher.com/micro-clearfix-hack/
@mixin clearfix {
    &::after {
        content: '';
        display: table;
        clear: both;
    }
}

// In your Sass file
.Item {
    @include clearfix;
}
```

#### Placeholders

Placeholders are a special type of selector that look similar to CSS classes, but use a `%` instead of a `.`. They aren't output directly when your SCSS is compiled. They use the `@extend` directive to allow CSS selectors to inherit their properties. This is how you write a placeholder:

```
#!scss
/// Placeholder defining the CSS properties needed to horizontally center an element
%center {
    display: block;
    margin-left: auto;
    margin-right: auto;
}
```

To use this placeholder, use the `@extend` directive inside a selector:

```
#!scss
.Container {
    @extend %center;
}
```

The resulting CSS will look like this:

```
#!css
.Container {
    display: block;
    margin-left: auto;
    margin-right: auto;
}
```

When the SCSS file is compiled, it will grab the contents of the `%center` placeholder and apply it to `.Container`.

So what's the difference between a placeholder and a mixin? And which one should you use? Well, as with everything in our field: it depends. It depends on the context and what you are ultimately trying to do.

The best advice would be: if you need variables, use a mixin. Otherwise, extend a placeholder. There are two reasons for this:

* First, you can’t use variables in a placeholder. Actually you can but you cannot pass variables to your placeholders so you can’t generate context-specific CSS like you would do with a mixin.
* Second, the way Sass handles mixins makes them very inconvenient when you don’t use them with contextual variables. To put it simply: Sass will duplicate the output of the mixin every time you use it, resulting not only in duplicated CSS but also a bigger stylesheet.

Examples:

```
#!scss
@mixin center {
    display: block;
    margin-left: auto;
    margin-right: auto;
}

.Container {
    @include center;
}

.Image__Cover {
    @include center;
}
```

This will give the following CSS output:

```
#!css
.Container {
    display: block;
    margin-left: auto;
    margin-right: auto;
}

.Image__Cover {
    display: block;
    margin-left: auto;
    margin-right: auto;
}
```

Notice the duplicate CSS? It won’t do much harm if it’s only three lines duplicated, but if you have mixins dumping dozens of CSS lines and used multiple times across a project, those three lines could easily become 300. If we rewrite that same example using a placeholder instead of a mixin:

```
#!scss
%center {
    display: block;
    margin-left: auto;
    margin-right: auto;
}

.Container {
    @extend %center;
}

.Image__Cover {
    @extend %center;
}
```

It will give us this CSS output:

```
#!css
.Container, .Image__Cover {
    display: block;
    margin-left: auto;
    margin-right: auto;
}
```

Much more compact. Placeholders take advantage of selector grouping without repeating styles. So whenever you want to avoid writing the same properties over and over, knowing that they aren’t going to change, it is a good idea to extend a placeholder. This will result in a much leaner compiled stylesheet.

If you have the need for both fixed values and variables, you can use a combination of both mixins and placeholders:

```
#!scss
%center {
    display: block;
    margin-left: auto;
    margin-right: auto;
}

@mixin skin($color, $size) {
    @extend %center;
    
    background-color: $color;
    height: $size;
}

a { @include skin($color-white, 10em); }
b { @include skin($color-black, 5em); }
```

The mixin `@extends` the placeholder to insert the fixed values, then uses variables for the properties that can be different. This generates the following CSS:

```
#!css
a, b {
    display: block;
    margin-left: auto;
    margin-right: auto;
}

a {
    background-color: #fff;
    height: 10em;
}

b {
    background-color: #000;
    height: 5em;
}
```

### Commenting

[SassDoc](http://sassdoc.com/) is to Sass what JSDoc is to JavaScript, a documentation system to build pretty and powerful docs in the blink of an eye. SassDoc parses your source folder to grab documentation-specific comments. From there, it builds a data tree, that gets enhanced and filtered before being passed to the view. So you end up with a fully styled HTML document.

SassDoc must be installed with npm, so needless to say it depends on Node. To install, run the following line in your command line of choice:

`npm install sassdoc -g`

Then, write SassDoc-compliant comments. The syntax is very similar to JSDoc. Here is an example of a mixin extensively documented with SassDoc:

```
#!scss
/// Mixin helping defining both `width` and `height` simultaneously.
///
/// @param {Length} $width - Element’s `width`
/// @param {Length} $height [$width] - Element’s `height`
///
/// @example scss - Usage
///     .foo {
///         @include size(10em);
///     }
///
///     .bar {
///         @include size(100%, 10em);
///     }
///
/// @example css - CSS output
///     .foo {
///         width: 10em;
///         height: 10em;
///     }
///
///     .bar {
///         width: 100%;
///         height: 10em;
///     }
@mixin size($width, $height: $width) {
    width: $width;
    height: $height;
}
```

> **Note -** Three slashes (/) required.

A full list of SassDoc annotations can be found [here](http://sassdoc.com/annotations/).

The comment should start with the description of the item it precedes.

Any arguments should be documented as a `@param` in this format:  

* `@param {type} $name [default value] - description`

`@example` is not required, but should be used when the documented code has any level of complexity. When added, `@example` should contain both `scss usage` and `css output` sections


## Other

* Use [Normalize.css](http://necolas.github.io/normalize.css/) to “normalize” the code to a common baseline rather than resetting the base styling for elements across all browsers. Install with npm.
* Use a Clearfix technique. 
    * If using [Bootstrap](http://getbootstrap.com/), [Bourbon](http://bourbon.io/), or another framework, use the included clearfix. 
    * Another option, [http://nicolasgallagher.com/micro-clearfix-hack/](http://nicolasgallagher.com/micro-clearfix-hack/)
* Avoid `overflow: hidden` 
    * It hides content and child elements with no scrollbars when the browser window is smaller than the container. 
    * It interferes with margins, borders, outlines and absolutely positioned elements. 
    * It causes problems with application of CSS3 properties, such as box-shadow, text-shadow and transforms.
* Avoid hiding text with -9999px hack. 
    * If you need to hide text, use [The New Kellum Method](http://scottkellum.com/2013/10/25/the-new-kellum-method.html). Now that @font-face is supported just about everywhere we can take advantage of it to load a font with characters that have no width and make no marks. Simply calling a font like this will make the text invisible. 
        * `.hide-text { font-family: iconfnt; }`
    * There is also the [older Kellum Method](http://www.zeldman.com/2012/03/01/replacing-the-9999px-hack-new-image-replacement/)
        * `.hide-text { text-indent: 100%; white-space: nowrap; overflow: hidden; }`
* Along the same lines, if you need to hide an element but keep it accessible, avoid using display: none. Use the visually hidden trick from this [CSS-Tricks article](https://css-tricks.com/places-its-tempting-to-use-display-none-but-dont/)

```
#!css
.HiddenElement {
    position: absolute;
    overflow: hidden;
    clip: rect(0 0 0 0);
    height: 1px;
    width: 1px;
    margin: -1px;
    padding: 0;
    border: 0 none;
    font-weight: normal;
}
```

* Use CSS3 and HTML5 (border-radius, box-shadow, text-shadow, gradients, box-sizing, etc.). Autoprefixer is set to run on compiled CSS files in the build tasks to add prefixes where necessary. 
* Utilize progressive enhancement with Modernizr  
    * [http://modernizr.com/](http://modernizr.com/)  
    * [http://caniuse.com/](http://caniuse.com/)  
    * [http://colorzilla.com/gradient-editor/](http://colorzilla.com/gradient-editor/)

## Things to Avoid

* Don't use html tags in selectors unless you want to add css rules for all those elements on the page. 
    * `.PatientList` or `.PatientList__Item`, not `ul.PatientList` or `.PatientList li` 
    * Here's a good article on [selector performance](http://cssguidelin.es/#selector-performance). 
* Don't use BEM syntax to nest more than four levels, if it can be helped. This keeps the class names on the html side from getting too unwieldy.
* Don't directly reference fonts or colors outside of the colors.scss and fonts.scss files. Reference the variables created inside those files instead. 
* Don't use IDs as selectors since they have very high specificity. 
    * `.Header__Logo`, not `#header-logo`
* Don't write vendor prefixes. The build process will add them for you.
* When using a preprocessor, don't directly reference colors or fonts outside of the colors.scss and fonts.scss files. Reference the variables created inside those files instead. 

## Tools of the Trade

* [Sass](http://sass-lang.com/documentation/file.SASS_REFERENCE.html)
* [Bootstrap](http://getbootstrap.com/), A popular HTML, CSS, and JS framework for developing responsive, mobile first projects on the web.
* [Zurb Foundation](http://foundation.zurb.com/), An advanced responsive front-end framework.
* [Spritesmith](https://github.com/Ensighten/spritesmith) and [gulp.spritesmith](https://github.com/twolfson/gulp.spritesmith)

## Further Reading

* [CSS Guidelines](http://cssguidelin.es/)
* [Sass Guidelines](http://sass-guidelin.es/)
* [The Importance of a Styleguide](http://cssguidelin.es/#the-importance-of-a-styleguide)
* [MindBEMding – Getting Your Head ’Round BEM Syntax](http://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/)
* [Working with BEM at Scale — Advice From Top Developers](http://www.sitepoint.com/working-bem-scale-advice-top-developers/)
* [Sass](http://sass-lang.com/documentation/file.SASS_REFERENCE.html)