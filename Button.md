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

# Representation Component (Rendering, Icons)

Buttons can be assigned one or more [representation](https://github.com/devleaks/cockpitdecks/wiki/Button-Rendering).

The simplest representation is a static icon image.
Each icon is a square PNG image. 128x128 is sufficient for all decks (as of 2022).
(Internally, cockpitdecks normalizes icon sizes to 256x256 pixels for sharper images.)
Decks will resize the image to the appropriate size for the device. (Size is different for different deck model.)

In addition to the icon, a label may be laid over the image.
It is possible to control the label text, font, size, color and position (lateral left, center, right, vertical top, middle, bottom or image).

The text of a label can be staticly defined in the layout or variable through some dataref values and formating.

