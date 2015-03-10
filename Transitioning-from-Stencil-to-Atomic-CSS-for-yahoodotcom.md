## base.css 

Unlike Stencil, the [base style sheet](https://git.corp.yahoo.com/yahoodotcom/yahoocss/blob/master/css/base.css) for yahoodotcom does a `margin`/`padding` reset on almost all elements, including lists and headings. It also removes `font-weight: bold` from headings and style them all with a default font-size of `16px`.

## Class changes

These classes exist in Stencil but are not included in Atomic CSS (or they may have been replaced with something else)

### `.ResetChildren`

Because of the styles in the new `base.css` we thought there was no need for this rule:

```css
.ResetChildren * {
    margin: 0;
    padding: 0;
}
```

### `Bd-0` 

`Bd-0` in Stencil is `Bdw-0` in Atomic as we have extended the border rules to express `width` (`Bdw-`), `style` (`Bds-`), and `color` (`Bdc-`). 

### `.Grid`

There is no `Grid` class anymore. Meaning you now need to remove the white-space in the markup between nodes if you are planning to create inline-block constructs. To do so, you can either remove the white-space or use html comments between the nodes.

### `.Grid-U`

`.Grid-U` is now `.Ib-box` (that's a capital `i`, not a `l`):
```css
.Ib-box {
    display: inline-block;
    *display: inline;
    zoom: 1;
    vertical-align: top;
}
```

Use `Ib-box` for your inline-block constructs.

### `.NestedHidden` and `.RevealNested`

Atomic CSS provides **advanced** classes which allow us to remove the following rules: 
```css
:root .NestedHidden {
    opacity: 0;
}
:root .NestedHidden:focus,
:root .RevealNested:hover .NestedHidden,
:root .RevealNested-on .NestedHidden {
    opacity: 1;
}
```

You can now create the same style above using classes like these:

