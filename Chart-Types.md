``` 
LegendItem = {
  title: String,
  colour: String
}

Line = {
  datapoints: Datapoint[],
  colour: LineColour,
  title: String
}

Datapoint = {
  x: Number,
  y: Number
}

LineColour: {
  line: String,
  text: String
}

ChartPart = {
  label: String,
  value?: Number, //uses percent as value if value is not present
  percent: Number
}
```