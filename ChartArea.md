# Outline
Chart area shows rectangles defined by a percentage width. Each rectangle can contain a smaller square inside that has an area given by a percentage of the parent rectangle. The height is fixed, but width will change dependent on container. A legend is rendered if the prop is present.

N.B. As the innerSquare is square, the maximum percentage it can be is its parent's height/width ratio.

_To make responsive, possibly flip to column instead of row...?_

# Props

```
datasets: OuterRect[],
height?: Number // default: 180
id: String,
units?: String, //default: %
legend?: Legend[]

TYPES
OuterRect = {
  ...Rect,
  class: String,
  innerSquare: Rect
}

Rect = {
  title: String,
  value: Number,
  percent: Number
}
```