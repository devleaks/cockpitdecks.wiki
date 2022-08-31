A Button is a representation of a single button or key on the Stream Deck device.

A button mainly contains 2 components:
1. An action component that defines what the button will do when pressed.
1. A representation component that defines what the button displays (image, text...).

Buttons have a type that defines both above component.

For example, the simplest type 'single' defines
1. A representation to show on the button image when the deck is started
1. A action to be performed when the button is pressed
1. And optionally, a another representation to reflect that the button was pressed or
   to reflect a state change in the X-Plane simulator.


Stream Deck device sends an event
1. when a button is pressed (state is true) or
1. when a button is released (state is false).

To interface with X-Plane, we have the following hooks:
1. Execute a command "once"
1. Execute a command when a button is pressed and maintained pressed
1. Read datarefs values

Buttons have to cope with those basic elements to create interactive buttons on the Stream Deck device displays.