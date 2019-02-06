# Outline
VMap contains the following components as outlined in this [diagram](https://www.lucidchart.com/invitations/accept/0e539c99-acf0-4a9f-bd4b-2512623e103b): `VMap` -> `FilterPane` -> `Filters` -> `Facet` -> `Dataset`

## Components

### VMap
Handles which layers are currently shown on the map as well as the logic for adding layers and controls to the map. Only one set of layers, indicated by `currentLayerSetId`, can be shown at a time.

`layers-control.js` contains JS defining the map controls. 

`mixin-carto` contains methods for creating carto tiles, sql and css.

### FilterPane
A wrapper for the filters that can be toggled as open or closed. The `FilterPane` is also responsible for loading filters and passing these to the filters.

_Suggestion: possibly move the loading of filters into the `Filters`_

### Filters
Each filter has a name and set of datasets. The datasets are passed to a `Facet` component. Currently there is only one `Facet` per filter.

### Facet
A facet contains one or more `Dataset`s

### Dataset
A `Dataset` contains information about a set of layers that can be applied to the map as well as the legend and name shown in the `FilterPane`.

The `Dataset` can be selected or deselected and will request that layers are hidden or shown (and added if necessary) on the map.

## Events

The events are used via an eventHub to communicate between `VMap` and `Dataset`. In theory, `VMap` knows only about layers and the `Dataset` contains the information defining theses layers. The events used are:

`map-set-current`: `Dataset` requests a set of layers to have visibility set to visible

`map-hide-layers`: `Dataset` requests a set of layers to have visibility set to none

`map-create-layer`: adds a layer to the map

`map-reload-layers`: marks all layers to be re-created when before showing and re-creates all currently selected layers to the map

`deselect-${datasetId}`: deselects the given dataset

## Layer lifecycle
Initially no layers exist on the map.

**On selecting a dataset:**

N.B. Deselection logic is as in step 5 onward

1. Check if selected dataset layers are created
2. If not created create dataset by emitting `map-create-layer`
3. Set current dataset to be shown on map by emitting `map-set-curr`
4. Map sets the visibility of all contained layers to visible and emits `deselect-${datasetId}` for the currently selected dataset.
5. Dataset deselects the old dataset and asks the map to hide the corresponding layers by emitting `map-hide-layers`
6. Map sets visibility of old layers to none

_Suggestion: the order of removing after adding isn't very nice here... fix this?_