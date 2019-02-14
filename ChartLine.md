# Outline
This is a line chart that can take multiple lines and plot them on a graph. Targets (i.e. line markers) can be added for fixed x or y using xTargets/yTargets props.

# Props

```
lines: Line[],
xTargets?: XTarget[],
yTargets?: YTarget[],
axisLabels?: AxisLabel[],
hasLegend?: Boolean, // default: true
fontSize?: Number, // default: 14
xAxisConfig?: AxisConfig,
yAxisConfig?: AxisConfig,
chartPaddingSides?: Number, // default: 80
svgConfig?: SvgConfig

TYPES

AxisLabel = {
  x?: String[] // elements => lines
  y?: String[]
}

AxisConfig = {
  precision: Number // default: 1, precision of axis labels
  axisMarks: Number // default: x -> 10, y -> 8
}

SvgConfig = {
  height: Number, // default: 1000
  width: Number // default: 650
}

XTarget = {
  x: Number,
  lineStyle: LineStyle,
  label: String,
}

YTarget = {
  y: Number,
  lineStyle: LineStyle,
  label: String,
}

LineStyle = {
  colour: String // default: '#000000',
  strokeWidth: String // default: '2',
  dashArray: String // default '6 8'
}

```