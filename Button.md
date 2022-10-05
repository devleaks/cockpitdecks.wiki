A Button is a representation of a single button or key on the Stream Deck device.

A button mainly contains 2 components:
1. An action component that defines what the button will do when pressed and/or turned.
1. A representation component that defines what the button displays (image, text...).

Buttons have a type that defines both above component.

For example, the simplest type `push` defines

1. A representation to show on the button image when the deck is started
1. A action to be performed when the button is pressed
1. And optionally, a another representation to reflect that the button was pressed or
   to reflect a state change in the X-Plane simulator.


A deck device sends an event
1. when a button is pressed (state is true),
1. when a button is released (state is false),
1. when a knob is turned clockwise,
1. when a knob is turned counter clockwise.

To interface with X-Plane, we have the following hooks:
1. Execute a command "once",
1. Execute a command when a button is pressed and maintained pressed,
1. Read datarefs values

Buttons have to cope with those basic elements to create interactive buttons on the Stream Deck device displays.

## Icons

Buttons can be assigned one or more icons.

Each icon should be a square PNG image. 128x128 is sufficient for all decks (as of 2022).
Decks will resize the image to the appropriate size for the device. (Size is different for differnet deck models.)

In addition to the icon, if present, a label will be laid over the image.
It is possible to control the label text, font, size, color and position (lateral left, center, right, vertical top, middle, bottom or image).


### Icon Naming for Airbus Aicrafts

There is an attempt at logically naming textual Airbus display switches.

(Alternatively, there is a flexible [Airbus Button Generator](https://github.com/devleaks/cockpitdecks/wiki/Button-Airbus)
for some textual buttons.)

If the button has a single display line (fire, etc.) its name is

`TEXT_COLOR[_ON|_OFF]`

If the button has two lines of text, the name is made of the text, followed by `_`, followed by the color of the text.
This is repeated for each of the two lines, with an additional `_` in between.

`TEXT1_COLOR1_TEXT2_COLOR2`

If the second text (bottom text) if surrounded by a frame, we add `_FR` to the name of the icon.

Valid Airbus colors are: `RED`, `DARK_ORANGE`, `GREEN`, `BLUE`, `WHITE`, `AMBER`, `LIGHT_AMBER`
(note: `LIGHT_AMBER` is really `WHITE` with some reflections added to it...)

##### Examples

`FAULT_AMBER_ALIGN_LIGHT_AMBER`

![FAULT_AMBER_ALIGN_LIGHT_AMBER](https://github.com/devleaks/streamdecks/blob/main/docs/images/FAULT_ALIGN.png?raw=true)


If the (bottom) text is framed in a highlight box, it is suffixed with _FR like so:

`NONE_ON_BLUE_FR`

![NONE_ON_BLUE_FR](https://github.com/devleaks/streamdecks/blob/main/docs/images/NONE_ON_BLUE.png?raw=true)

##### Cycles

When there is a succession of displayed states, they are named

`F.GREENS_{integer counter}`

![F.GREEN_SEQ](https://github.com/devleaks/streamdecks/blob/main/docs/images/F.GREEN_SEQ.png?raw=true)