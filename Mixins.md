# Mixin-focus-capture

***The modal must be hidden by using css and a conditional class to set display to something other than none. If v-if is used the component is not created and thus cannot be accessed to add focus logic!***

Traps the focus to all focusable elements inside the 'modal' element. The modal element is defined by assigning `this.mixinModalId` or is taken as the entire Vue component if `this.mixinModalId` is not defined.

`this.mixinTriggerId` should be the button responsible for opening the modal. The focus is returned to this element when the modal is closed, if this data property is set. On opening the modal, the first input is focused and tabbing will cycle through all inputs.

The mixin accepts as parameters: `toggleVariable`, `closeCallback`, `openCallback`

The mixin will first try to append focus logic to the open and close methods used by the component using the mixin. For this logic to work, the event object must be passed to the open and close methods. This is used to only apply auto-focussing when using a keyboard to navigate. (The check doesn't work in IE and will always apply auto-focussing). If no event is passed, no auto-focussing will take place.

If the callbacks aren't provided, the mixin will watch the `toggleVariable` to see when the modal/popup closes and opens. Auto-focussing takes place for keyboard and mouse clicks using this method.

If the open and close methods exist on different components (therefore relying on a store or events to close and open the modal/popup), the latter method of watching the `toggleVariable` can still be used.

The close and open methods on the component should not take any parameters beyond the event. If this is necessary, consider extracting the logic that controls _only_ displaying/hiding the popup/modal into new close/open methods.

# Mixin-focus-mocker
Listens for `add-mock-focus` and `remove-mock-focus` events from the `focusMockerHub` and sets a data attribute `currentMockFocusId` on the Vue instance. The method `hasMockFocus(id: String): Boolean` can be used to apply conditional focus classes within the Vue component.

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