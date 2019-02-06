# Outline
Renders a bar chart with horizontal bars. Animations to grow bars from 0 and then fade in labels are included.

## Props
```
id: String
data: {name: String, value: Number}[]
propsConfig: Config

TYPES
//defaults shown as type is obvious from these
Config = {
  width: 550, // width of svg (this is rescaled so is only relevant when considered relative values)
  height: 240, // height of svg (" ")
  marginLeft: 50, // margin on left of chart, inside svg
  marginRight: 20, // same on right
  marginBottom: 30, // you guessed it

  sortByValue: true, // sort bars from largest two smallest going downwards
  unit: '%', //unit on labels
  barLabelPadding: 10, // padding between bar end and bar label

  yDomainPadding: .5, // padding as fraction of total bar space
  yTickPadding: 10, // padding between y labels and y ticks
  yTickSize: 0,  // length of y ticks

  xAxisMax: undefined, // max value on x axis, defaults to max value in data
  xTickCount: 6, // number of ticks on x axis
  xTickPadding: 10, // as for y
  xTickSize: 0,
}
```