#Outline
Chart area shows rectangles defined by a percentage width. Each rectangle can contain a smaller square inside that has an area given by a percentage of the parent rectangle.

#Props

```
datasets: OuterSquare[],
height: Number // default: 180
id: String,
units: String, //default: %
legend: Legend[]

TYPES
OuterSquare = {
  ...Sqaure,
  class: String,
  innerSquare: Square
}

Square = {
  title: String,
  value: Number,
  percent: Number
}
```