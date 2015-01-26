## Overview

This document describes the class name syntax followed by the atomizer tool. This syntax was crafted to drive consistency with the generated class names as it helps consumers to understand how rules are written and how to use them. Changing this syntax would require a major version bump since it won't be backwards compatible.

## Syntax

`.Property-value_identifier[:pseudo-class][::pseudo-element][--breakpoint_identifier]`

where:

  * `Property` is [capitalized](http://en.wikipedia.org/wiki/Capitalization) following [Emmet](http://docs.emmet.io/cheat-sheet/) cheatsheet with no separator between words such as dashes or new capitals. For any occurrences of `left` and `right` keywords or its abbreviated form in [Emmet](http://docs.emmet.io/cheat-sheet/) `l` and `r`, the `start` and `end` keywords should be used respectively. e.g. `Mend`, `Bdstart`, etc.
  * `[-value_identifier]` in lowercase with values separated by one underscore. The value identifiers that are only provided by atomic.css rules are abbreviated with the first letter of the value. Two letters should be used when there's more than one value with the same starting letter. The second letter is the next different character among the values (e.g. `sb` for `space-between`, `sa` for `space-around` and `st` for `stretch`). For any occurrences of `left` and `right` keywords, `start` and `end` is used (e.g. `-start_t` meaning 'start top'). Custom arbitrary values that are not provided by the default rules in atomic.css should use keywords such as `.Bxs-heading` or `.Fz-xl`. These keywords are arbitrary and are defined by the consumer of atomic.css.
  * `[:pseudo-class]` optional suffix indicating that this class applies to a [pseudo-classes](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes) only. This should be all lower-case with no abbreviations. Words should be separated by one dash, exactly like the original pseudo class (e.g. `Td-u:hover`, `Td-u:only-child`).
  * `[::pseudo-element]` optional suffix indicating that this class applies to [pseudo-elements](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-elements) only. This should be all lower-case with no abbreviations. Words should be separated by one dash, exactly like the original pseudo element (e.g. `Td-u::before`).
  * `[--breakpoint-identifier]` optional property suffix that adds the breakpoint context to the rule. A breakpoint indicates that this rule will only take effect within a CSS media query breakpoint. Valid values are `sm` for small, `md` for medium and `lg` for large. The length values of each breakpoint are described in the config object.

Examples:

   * `D-n`: `.selector {display: none}`
   * `Fz-s`: `.selector {font-size: small}`
   * `Td-u:hover`: `.selector:hover {text-decoration: underline}`
   * `Td-u:focus`: `.selector:focus {text-decoration: underline}`
   * `Td-u:dir(rtl)`: `.selector:dir(rtl) {text-decoration: underline}`
   * `Td-u:hover::after`: `.selector:hover::after {text-decoration: underline}`
   * `Td-u::after`: `.selector::after {text-decoration: underline}`
   * `Td-u::before`: `.selector::before {text-decoration: underline}`
   * `Td-u::first-letter`: `.selector::first-letter {text-decoration: underline}`
   * `Td-u::first-line`: `.selector::first-line {text-decoration: underline}`
   * `Td-u::selection`: `.selector::selection {text-decoration: underline}`
   * `Bxs-n`: `.selector {box-shadow: none}`
   * `Bxs-a--lg`: `@media (min-width: 1200px) {.selector {box-shadow: arbitrary-value-a}}`
   * `Bxs-b--lg`: `@media (min-width: 1200px) {.selector {box-shadow: arbitrary-value-b}}`
   * `Bxs-a:hover--lg`: `@media (min-width: 1200px) {.selector:hover {box-shadow: arbitrary-value-a}}`
   * `Mend-0`: `.selector {margin-end: 0}`
   * `Bgp-start_t`: `.selector {background-position: left 0}`
   * `Ta-start`: `.selector {text-align:left}`
   * `Cl-start`: `.selector {clear:left}`
   * `Bdstart-0`: `.selector {border-left:0}`