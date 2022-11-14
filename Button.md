A Button is a representation of a key, knob, or slider on the deck device.

A button contains 2 components:
1. An activation component that defines what the button will do when pressed and/or turned.
1. Optionally, if it is rendered on the device, a button will have a representation component that defines
   what the button displays (image, overlay label and text, or sometimes simply a color, etc.).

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

# Activation Component (X-Plane Commands)

The [Action](https://github.com/devleaks/cockpitdecks/wiki/Button-Actions) definition part
of the button configuration defines what Cockpitdeck will ask X-Plane
to do when a button is pressed, touched, or turned.

A deck device sends an event
1. when a button is pressed (state is true),
1. when a button is released (state is false),
1. when a knob is turned clockwise,
1. when a knob is turned counter clockwise.

To interface with X-Plane, we have the following hooks:
1. Execute a command "once",
1. Execute a command when a button is pressed and maintained pressed,
1. Write datarefs values to reflect actions by the user,
1. Read datarefs values to change the appearance of a button.

Buttons uses those basic elements to create interactive buttons representation on deck device displays
in a [varied](https://github.com/devleaks/cockpitdecks/wiki/Button-Actions) way.

# Representation Component (Rendering, Icons)

Buttons can be assigned one or more [representation](https://github.com/devleaks/cockpitdecks/wiki/Button-Rendering).

The simplest representation is a static icon image.
Each icon is a square PNG image. 128x128 is sufficient for all decks (as of 2022).
(Internally, cockpitdecks normalizes icon sizes to 256x256 pixels for sharper images.)
Decks will resize the image to the appropriate size for the device. (Size is different for different deck model.)

In addition to the icon, a label may be laid over the image.
It is possible to control the label text, font, size, color and position (lateral left, center, right, vertical top, middle, bottom or image).

The text of a label can be staticly defined in the layout or variable through some dataref values and formating.

