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

### Naming Conventions


### Media Queries
In most cases styles should be declared mobile first, then enhanced with min-width media queries. By doing this we create a base experience that all devices can use and one that does not require media query support.