# Outline

VSelect is a custom select element that can be used as both a single- and multi-select. The selected option name(s) are displayed within the select toggle. For single select, upon selection the dropdown closes. For multi-select the dropdown remains open.

A dropdown is 'disabled' if it contains no options - this adds the class `ui-select--disabled`

The default toggle text can be customised by changing `DEFAULT_SELECT_MESSAGE` and `DEFAULT_MULTISELECT_MESSAGE`.

## Props

VSelect takes the following props:

```
Option: {id: Number|String, name: String}

// used to configure the select element
config = {
  id?: Number|String //required if label is given
  label?: String
  isMultiple: Boolean
}

// the dropdown options to be shown
options: Option[]

// the initially selected option
selected: Option | null
```

## 2-way binding
When an option is selected an event `update:selected-option` is emitted with the selection(s) as the event payload.

## Using with a form
In order to link with a form there is a hidden input with id = `${this.config.id}-hidden`. Make sure to check what you are using for v-model. This is currently `selectedInternal.name` which will only work for a single select. 

_This needs a more generic solution_