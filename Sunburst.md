# Outline
Forms a sunburst/doughnut/donut chart

## Props

```
data: { 
  name: String,
  children: {
    name: String,
    size: Number, // data value
    breakdown: { // sub categories within children - not shown in diagram, but shown in the description on hover
      name: String,
      size: Number
    }[]
  }
},

//default values shown instead of types - types can be inferred
propsConfig: {
  fractionalStrokeWidth: 0.01 // stroke width as a fraction of the chart width
}
```