# Mixin-focus-capture
Traps the focus to all focusable elements inside the 'modal' element. The modal element is defined by assigning `this.mixinModalId` or is taken as the entire Vue component if `this.mixinModalId` is not defined.

`this.mixinTriggerId` should also be defined as the button responsible for opening the modal. The focus is returned to this element when the modal is close. On opening the modal, the first input is focused and tabbing will cycle through all inputs.

# Mixin-focus-mocker
Listens for `add-mock-focus` and `remove-mock-focus` events from the `focusMockerHub` and sets a data attribute `currentMockFocusId` on the Vue instance. The method `hasMockFocus` can be used to apply conditional focus classes within the Vue component.

For this to work you must
* include the following before instantiated the main Vue app
```
import FocusMockerHub from 'path/to/component'
export const focusMockerHub = new Vue(FocusMockerHub)
```
* add `:data-mock-focus-id="mockFocusId"` to inputs whose focus is copied, where `mockFocusId` is the id of the element receiving fake focus.

## FocusMockerHub
This is a template-less Vue component that watches for blur and focus events, checks if these involve elements with the attribute `data-mock-focus-id` and if so emits events with the id of the element that should receive or lose mock focus.

# Mixin-popup-close-listeners
Adds event listeners for clicks outside the component or escape keydown events and calls a function, passed to the mixin as a parameter (that should close the associated popup). which events are listened to can be configured by the params `closeOnClickOutside` and `closeOnEscKeypress`
