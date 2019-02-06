# VNav

## Outline
VNav is a simple nav that can be both a burger nav and nav bar. It also allows for dropdown nav items. A nav item will be a dropdown item if the page has children. Pages with children currently do not act as links.

## Props

```
TYPES
----------
Page: {
  id: Number|String
  label: String
  url?: String
  children?: Page[]
}

PROPS
----------
// the nav will always be styled as a burger nav, regardless of screen size
isAlwaysBurger: Boolean

pages: Page[]
```

## Slots
The nav has a slot that will align to the left, next to the home icon, and another that will sit on the right, to the left of the burger icon (if shown)