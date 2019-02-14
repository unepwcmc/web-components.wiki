#Outline
Chart area shows rectangles defined by a percentage width. Each rectangle can contain a smaller square inside that has an area given by a percentage of the parent rectangle.

#Props

```
datasets: {
  title: String,
  class: String,
  value: Number,
  percent: Number,
  innerSquare: {title: String, value: Number, percent: Number}
}[],
height: Number // default: 180
id: String,
units: String, //default: %
legend: Legend[]
```