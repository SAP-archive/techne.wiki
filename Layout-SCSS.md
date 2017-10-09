# Columns
The base grid is 12 columns with a consistent gutter — `$tn-width--gutter` — between each; there is no gutter on the outside. Use `.tn-col--` with the number of columns to span, e.g., `.tn-col--2`.

- Must be inside a cleared box like `.tn-container`. Helper class `.tn-has-clearfix` is also available.
- A base class `.tn-col` is **NOT** required.
- Columns will always stack below `s` breakpoint, there are no responsive classes (see below for flow options).
- Add `.tn-col--shift-` with the number of columns to skip, e.g., `.tn-col--shift-1` will add left margin equal to one column.

## Examples
**Create two columns equal width**
```
<div class="tn-container">
    <div class="tn-col--6"></div>
    <div class="tn-col--6"></div>
</div>
```

**One container indented by the width of two columns**
```
<div class="tn-container">
    <div class="tn-col--10 tn-col--shift-2"></div>
</div>
```


12 column layout 


# Helpers