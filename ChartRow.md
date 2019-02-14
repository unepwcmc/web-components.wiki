# Outline
This is a simple set of rows with value and text labels.

# Props

```
title: String,
theme: String, //must correspond to css class
rows: Row[],
units: String //default: %

TYPES

Row = {
  label: String,
  value?: Number, //uses percent as value if value is not present
  percent: Number
}
```