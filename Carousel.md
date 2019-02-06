# Outline
The `Carousel` has `CarouselSlide` children and has a continuous loop to show these. This works by cloning the slides twice, shifting all slides visibly and then reordering them all invisibly afterwards.

No controls are shown if only one slide is present. Otherwise, there are slide indicators (up to a maximum hardcoded in the Vue component), that can be used to directly select slides, and next and previous buttons. There is also a pause button to stop to slideshow. The timer is reset when the user changes a slide manually.

Slide change transitions should be defined as children of a transition class as the transition class is removed when invisibly moving elements e.g.
```
.transition {
  &.carousel__slides {
    transition: transform $transition-options;
  }
}
```

## Carousel Props

```
title: {
  default: 'Carousel',
  type: String
},
showTitle: { // if false, the title is still found by screen readers
  default: false,
  type: Boolean
},
showArrows: {
  default: true,
  type: Boolean
},
showCount: { // Shows text saying Slide n of N, if false, the title is still found by screen readers
  default: false,
  type: Boolean
},
slideIntervalLength: {
  default: 0, // The delay in ms between slide changes. If 0 slides do not automatically change
  type: Number
},
showAllIndicators: {
  default: false, // Forces all indicators to be shown even if there are more than the limit given
  type: Boolean
}
```

## CarouselSlide Props

```
slidesPerFrame: {
  default: 1,
  type: Number
}
marginSize: {
  default 40, // margin between slides (left and right, so total separation is twice this) 
  type: Number
}