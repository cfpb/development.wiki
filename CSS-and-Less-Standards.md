## Existing standards

* [General Practices](https://[ghe-url]/pages/CFPB/dev-manual/code-general.html)
* [CSS](https://[ghe-url]/pages/CFPB/dev-manual/css.html)
* [Naming Conventions from Capital Framework](http://cfpb.github.io/capital-framework/contributing/#follow-our-css-naming-conventions)

## New standards
### CSS Property Order

Box model properties go first, in order from inside the box out, followed by positioning.

Remaining properties are in alphabetical order.

```css
.selector {
    /* Display & Box Model */
    display: inline-block;
    box-sizing: border-box;
    width: 100px;
    height: 100px;
    padding: 10px;
    border: 10px solid #333;
    margin: 10px;
    overflow: hidden;

    /* Positioning */
    position: absolute;
    top: 0;
    right: 0;
    bottom: 0;
    left: 0;
    z-index: 10;

    /* Other */
    background: #000 url('../img/bg.png') no-repeat center top;
    color: #fff;
    cursor: pointer;
    font-family: sans-serif;
    font-size: 16px;
    font-style: italic;
    font-weight: bold;
    line-height: 1;
    list-style: none;
    text-align: right;
}
```

_N.B.: It is not necessary to include the group headings in your actual CSS. They are just for clarity in this example._

### Naming Conventions
Custom [BEM ("Block Element Modifier")](https://en.bem.info/method/definitions/) format:

```css
.block-name
.block-name_element-name
.block-name__block-modifier
.block-name_element-name__element-modifier
```

#### Avoid creating elements of modifiers
Appending an element name to a modifier class can result in a confusing class name like `.list__space_item`. Avoid this in favor of using a descendant, like this: `.list__spaced .list_item`.

### Media Queries
In most cases styles should be declared mobile first, then enhanced with `min-width` media queries. By doing this we create a base experience that all devices can use and one that does not require media query support.

**Let's update this language to make it clear that `max-width` rules can be appropriate when use of `min-width` would force a lot of property overriding.**

### Guidance on usage of preprocessor features

Let's add some thoughts and tips about how best to leverage the power of Less (or other preprocessors) without making our code overly complex. E.g., suggested maximum number of nesting levels, when to use variables, usage of `unit`, when to use `extend`, etc.

#### Variables

* Colors (use generic variable names like recent Flapjack update)
* Breakpoints: standard variable names for commonly used breakpoints