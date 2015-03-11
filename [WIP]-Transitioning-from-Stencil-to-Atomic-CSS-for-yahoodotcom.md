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

### `.Grid-U-*-*`

With Atomic, authors are free to express widths the way they want. In other words, one can now use `W-1/2`, `W-6/12`, or `W-50%` in lieu of `Grid-U-1-2`. 

**Note** that arbitrary values using `px`, `em`, or any other unit can be passed as suffix (i.e. `W-50px`).

### `.NestedHidden` and `.RevealNested`

Atomic CSS provides **advanced** classes which allow us to abandon the following rules: 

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

As we can now create the same styles above using classes like these:

```html
<ul class="selector">
    <li class="Op-0 Op-1:f selector:h/Op-1">Item</li>
</ul>
```

The list item is transparent (`Op-0`) but it will be opaque on `focus` (thanks to the `:f` modifier) and also when the list is hovered over because `selector:h/Op-1` creates the following rule in the style sheet:

```css
.selector .selector\:h\/Op-1 { opacity: 1; }
```

This is how you construct this kind of class to be used in the markup:

`<selector>:<h>/<atomic class>`

   * `<selector>` *must be* a class (it cannot be an `id` nor a `type`) and it must be applied to an ancestor of the node onto which the class is applied.
   * `:` to indicate the following letter stands for a `pseudo-class` 
   * `<h>` is the pseudo-class to be used as a trigger - in this case it will be `:hover`
   * `/` acts as a descendant combinator. On its left we have a reference to an ancestor, on its right is shows the Atomic class to be applied
   * `<atomic class>` is a atomic class of your choosing

**Important note** `:<h>` is optional as this syntax can also be used to style elements *contextually*, for example:

```html
<div id="modal" class="D-n modalOpen/D-b"></div>
```

The above classes will create the following rules:

```css
.D-n {
    display: none;
}
.modalOpen .D-b {
    display: block;
}
```

Which means the modal will be hidden unless it is in the context of `.modalOpen`.

### `.SuperSlowTrans`, `.SlowTrans`, and `.FastTrans`

The following rules do not exist in Atomic CSS as one can use `.Trsdu-3s`, `.Trsdu-.8s`, and `.Trsdu-.3s` with Atomizer. In other words, we use the prefix `Trsdu` for `transition-duration` and we use the suffix as value.
 
```css
.SuperSlowTrans {
  transition-duration: 3s;
}
.SlowTrans {
  transition-duration: .8s;
}
.FastTrans {
    transition-duration: .3s;
}
```

### `.BreakPoint`

Atomic CSS does RWD differently than Stencil. Please check the [grid demo page](http://acss.io/tutorials/grid.html) on acss.io 

### Borders 

`Bd-0` in Stencil is `Bdw-0` in Atomic as we have extended the border rules to express `width` (`Bdw-`), `style` (`Bds-`), and `color` (`Bdc-`). 

### `.Divided`

No equivalent in Atomic CSS. *Please open an issue if you think there is value to add this helper class into Atomic CSS*.

### `.SeparatedUnits`

No equivalent in Atomic CSS. *Please open an issue if you think there is value to add this helper class into Atomic CSS*.

### `.SeparatedThumbs`

No equivalent in Atomic CSS. *Please open an issue if you think there is value to add this helper class into Atomic CSS*.

### `.Ratio-*`, `.SquareBox`, `.PortraitBox`, `.LandscapeBox`, and `.RatioWrap`

Atomic CSS does not include those helpers since they can easily be replaced with `Pos-r H-0`. 

### `.Ratio-*-*`, `.SquareBox`, `.PortraitBox`, and `.LandscapeBox`

Atomic CSS does not include those helpers since they can easily be replaced with classes such as:

   * Pb-75%
   * Pb-56.25%
   * Pb-52.25%
   * Pb-100%
   * Pb-150%
   * Pb-50%

### `.RatioBox` and `.Stretch`

Atomic CSS does not offer a `.RatioBox` or `Stretch` class but it includes `StretchedBox` which contains the same styles.

### `.Lhh-*`

In Stencil, these classes are meant to style an element with the same `height` and `line-height`. There is no such classes in Atomic CSS, authors should use classes like `H-20px Lh-20px` to get the same result. 

### `.BackgroundPic`

No equivalent in Atomic CSS. *Please open an issue if you think there is value to add this helper class into Atomic CSS*.

### `.BackgroundChange`, and `.BackgroundChange-w`

The rules below can easily be emulated via Atomic classes, respectively `Bgc-f5f5f5:h` and `Bgc-fff:h`.
 
```css
.BackgroundChange:hover {
  background-color: #f5f5f5;
}
.BackgroundChange-w:hover {
  background-color: #fff;
}
```

### `.ChildrenToBeFloats`, `.ChildrenToBeGrid`

No equivalent in Atomic CSS. *Please open an issue if you think there is value to add this helper class into Atomic CSS*.

### `.Rotate-90` and the like

Atomic CSS does not include these classes yet, but we are [working on including them](https://github.com/yahoo/atomizer/issues/83) in lieu of helpers.

### `.RibbonRed`, `.RibbonGrey`, `.RibbonStart`, `.RibbonEnd`, etc.

Atomic CSS does not include these classes as it would require Design approval first.

### `.MouseOver-TextDecoration`

Atomic CSS does not include these classes as Atomic syntax allows to do things like `Td-u:h` which creates the following rule:

```css
.Td-u\:hover {
    text-decoration: underline;
}
```

### `.LineClamp`

This helper class does not yet exist in Atomic CSS as [we are planning to do some magic there](https://github.com/yahoo/atomizer/issues/82) rather than using the almost 100 lines of CSS this styling requires in the style sheet.

The suggested syntax for now is in the form of `LineClamp-372px`.
The first digit in the suffix is the number of lines you want, followed by the height you need; that's the number of line * `font-size` * `line-height`. For example, if the `font-size`/`line-height` of the box you're styling with `LineClamp-*` is 16px/1.5 and you want to show 2 lines, the suffix to use should be `248px`:

   * 2 as the first digit to get a 2 lines limit
   * 48px which is the result of `16px * 1.5 * 2`

### Other classes that did not make the cut

   * `.App-*`,
   * `.FancyBox`,
   * `.Carousel`,
   * `.AlertBadge`,
   * `.MailBadge`,
   * `.ALaFlickr`,
   * `.Separator`,
   * `.BottomBorderTag`,
   * `.SimpleTabs`,
   * `.MyTabs`,
   * `.NavTabs`,
   * `.NavPills`,
   * `.FilterBar`,
   * `.HeaderBar`,
   * `.NavStackRibbon`,
   * `.TabsArrowUp`,
   * `.TabsArrowDown`,
   * `. TabsArrowAbove`,
   * `.MoreLinks`,
   * `.MoreLinks-open`,
   * `.Filmstrip`,
   * `.BottomBorderTag`,
   * `. CustomCheckbox`,
   * `.DislikeCheckbox`,
   * `.ActionSave`,
   * `.ActionSelected`,
   * `.ActionTooltip`,
   * `.LookupBox`,
   * etc.