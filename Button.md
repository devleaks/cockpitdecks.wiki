A Button is a representation of a key, knob, or slider on the deck device.

A button contains 2 components:
1. An [activation](https://github.com/devleaks/cockpitdecks/wiki/Button-Activation)
   component that defines what the button will do when pressed and/or turned.
1. Optionally, if it is rendered on the device, a button will have a
   [representation](https://github.com/devleaks/cockpitdecks/wiki/Button-Rendering)
   component that defines what the button displays (image, overlay label and text, or sometimes simply a color, etc.).

The `type` of a Button defines the association of both above components.

For example, the simplest type `push` defines

1. A representation to show on the button image when the deck is started
1. A action to be performed when the button is pressed
1. And optionally, a another representation to reflect that the button was pressed or
   to reflect a state change in the X-Plane simulator.

A Button is defined in a small YAML-formatted structure.

```
buttons:
  - index: 0
    name: X-Plane Map
    type: push
    icon: map
    command: sim/map/show_current
    label: X-Plane Map
```
