Annunciators are a special kind of buttons that display their status on the button itself.
Their status changes with aircraft events and when they are pressed.

They are fairly standards in sizes, shapes and design.
Cockpitdecks makes an attempt at modelling them to use them for every single button that can display an image.
Cockpitdecks will actually build the image on the fly from button configuration and statuses fetched from X-Plane.


# Annunciator Sizes

Annunuciator buttons exist in different size.
We use 3 different annunciator sizes:
- Full, or large square (typically 1 inch x 1 inch)
- Medium rectangular (typically 5/8 inch x 1 inch)
- Small rectangular (typically ½ inch x 1 inch)

![Annunciator Sizes](https://github.com/devleaks/cockpitdecks/blob/main/docs/images/a-size.png?raw=true)

# Annunciator Parts

An annunciator button can be split into up to four "parts" that behave independently.
There are 6 possible configurations for parts.

- A configuration is a single annunciator part.
- B and C configuration have 2 independent parts, either vertically or horizontally split.
- D and E configuration have 3 independent parts.
- F configuration has 4 independent parts, 2 horizontally, 2 vertically.

![Annunciator Parts](https://github.com/devleaks/cockpitdecks/blob/main/docs/images/a-parts.png?raw=true)

# Annonciator Part

A part of a annoncator is used to display a status.

The status consists of either a word or text string (like ON, OFF, AVAIL, CAUTION...), or a LED display.

The LED display is limited to a number of predefined shapes:
- A single block led
- A 3-bar led block (common in modern Airbus cockpits)
- A single large dot
- A triangle (used for landing gear equipment in Airbus aircrafts.)

Please note that since the character font used for the text string can be user supplied,
it is possible to display windings, emoji or any other character in a truetype or open type font.

It is possible to programmaticaly create other display as well.

The foreground and background colors of each element can be set.

Currently, each annunciator part has a binary status: Either it is ON or OFF.
There is currently no annonciator that has more than two states.

Multi-state annunciators may be created in a future release.

![Annunciator Buttons Redenring](https://github.com/devleaks/cockpitdecks/blob/main/docs/images/a-display.png?raw=true)

# Annunciator Status

The annunciator has either a single, button-level status that drives all parts, or a status per annunciator part.

The status is determined by either a single dataref value, or by a dataref formula (Reverse Polish Notation formula).
In all cases, the value returned by the single dataref or by the formula is compared to 0 (zero).
Zero means the light is OFF, not lit. Different from zero means the light is ON.

# Annunciator Attributes

An annunciator only affect the representation of the button, its image, its displayed value.

## Hosting Button Attributes

```
    type: annunciator
    name: Demo
    label: DEMO
    label-color: white
    label-size: 18
    annunciator:
        ...
```

### Type

Specifies the button annunciator `type`.

To define a annunciator button, the following button types are provided:

- Display only annunciator (`annunciator`, no command)
- Single switch push button (On or Off, no more that 2 states, two commands, `annunciator-push`)
- "Animated" push button (single Push on button, single command, `annunciator-animate`)

"Animation" consists of _blinking_ annunciator part.

### Other, common elements

`label`, `label-color`, size, etc. are common to all buttons.

Button icon and multi-icon attribute may **not** be present in the button definition.

### Annunciators

The `annunciator` attribute contains all display information for the annunciator.

## Annunciator Attributes:

```
    annunciator:
      size: full
      type: B
      parts:
        ...
```

### Size

Specifies the size of the annunciator. Valid sizes are:

- Full
- Large
- Medium
- Small

Full and large are square annunciator.
Full size make use of the whole button area.
Large size insert the square annunciator in a frame that has the background color of the aircraft dashboard frame color.
Medium is a 5×8 rectangular button that occupies the whole with of the button area.
Small is a 1×2 rectangular button that occupies the whole with of the button area.

They all match standard annunciator sizes.

### Type

Specifies how the annunciator parts are organized on the button.

For each type, there will be a number of associated valid index values that need to be used
to designate each part of the annunciator.

For example, a `type: B` annonciator has 2 horizontal parts of equal size.
They are named, or indexed by value `B0` for the top part, and `B1` for the bottom part.

# Annunciator Part Attributes

```
      parts:
        B1:
          text: "ON"
          color: white
          font: DIN Condensed Black.otf
          framed: true
          invert: blue
          dataref-rpn: 1
```

The parts element is an dictionary of annunciator parts index with their name value (B0, B1, etc.)
Each part has the following element:

### text

If present, this is the text that will be displayed on the button.
If not present, cockpitdecks will search for a `led` attribute.

### led

If present, this is the drawing that will be displayed on the button.
If not present, cockpitdecks will search for a `text` attribute.

If no `text` or `led` attribute is found, cockpitdecks will report a warning and the part will not display anything.

### color

Color of the text or led when the annunciator part is ON.

### off-color

Color, optional. If provided, color of the text or led when the annunciator part is OFF.

### invert

Color, optional. If provided, color of the background of the part when the annunciator part is ON.

Note: When the annunciator part is OFF, the background color is the color of the button.

### framed

Boolean, optional. If provided, frames the text to highlight it. Has no effect on LED display.

### dataref

String, optional. Name of the dataref that drives the annunciator part.

### dataref-rpn

String, optional. Formula in RPN that drives the annunciator part.

Either `dataref` or `dataref-rpn` should be provided, not both.

# Example

## Defintions

The following page file only uses annunciator buttons:

```
name: Index
buttons:
  - index: 0
    type: annunciator-push
    annunciator:
      size: medium
      type: B
      parts:
        B0:
          color: lime
          led: bars
          dataref-rpn: 1
        B1:
          text: "FD"
          color: white
          font: DIN Bold
          font-size: 64
          dataref-rpn: 1
  - index: 1
    type: annunciator-push
    label: Small ECAM Button
    label-font: DIN Condensed Bold
    label-size: 17
    annunciator:
      size: small
      type: B
      parts:
        B0:
          color: (255, 255, 102)
          led: led
          dataref-rpn: 1
        B1:
          text: "ELEC"
          font-size: 56
          color: (255, 255, 102)
          dataref-rpn: 1
#    options: single_led
  - index: 2
    type: annunciator-animate
    name: ANIMATE
    annunciator:
      size: full
      text: "MASTER\nCAUT"
      color: orange
      font: DIN Condensed Black.otf
      font-size: 90
      dataref-rpn: 1
  - index: 3
    type: annunciator-push
    label: DOT Button
    annunciator:
      size: large
      type: E
      parts:
        E0:
          color: white
          led: dot
          dataref-rpn: 1
        E1:
          color: white
          led: dot
          dataref-rpn: 1
        E2:
          text: "ON"
          color: white
          font-size: 72
          dataref-rpn: 1
          framed: True
    options: dot
  - index: 4
    type: annunciator-push
    annunciator:
      size: small
      text: "ON BAT"
      color: darkorange
      font: DIN Condensed Black.otf
      font-size: 56
      dataref-rpn: 1
  - index: 5
    type: annunciator-push
    annunciator:
      type: B
      parts:
        B0:
          text: ""
        B1:
          text: "ALIGN"
          color: peachpuff
          font-size: 64
          font: DIN Condensed Black.otf
          dataref-rpn: 1
  - index: 6
    type: annunciator-push
    label: 1 LED Button
    annunciator:
      size: small
      type: B
      parts:
        B0:
          color: (255, 255, 102)
          led: led
          dataref-rpn: 1
        B1:
          text: "ELEC"
          font-size: 56
          color: (255, 255, 102)
          dataref-rpn: 1
    options: single_led
  - index: 7
    type: annunciator-push
    annunciator:
      type: B
      parts:
        B0:
          text: "SQUIB"
          font-size: 56
          color: peachpuff
          dataref-rpn: 1
        B1:
          text: "DISCH"
          font-size: 60
          color: darkorange
          framed: True
          dataref-rpn: 1
      options: sharp
  - index: 8
    type: annunciator
    name: BATTERY
    annunciator:
      text: "${dataref-rpn}"
      color: white
      font-size: 100
      dataref-rpn: 1
      font: Seven Segment
      dataref-rpn: 28.476895
      text-format: "{:02.1f}"
    label: BAT 1
  - index: 9
    type: annunciator-push
    annunciator:
      type: B
      parts:
        B0:
          text: "AVAIL"
          color: lime
          dataref-rpn: 1
        B1:
          text: "ON"
          framed: True
          color: deepskyblue
  - index: 10
    type: annunciator-push
    name: AVAILABLE
    annunciator:
      background-color: red
      type: B
      parts:
        B0:
          text: "AVAIL"
          color: lime
          dataref-rpn: 1
        B1:
          text: "ON"
          framed: True
          color: white
          dataref-rpn: 1
          invert: green
  - index: 11
    name: REGISTRATION
    type: annunciator
    annunciator:
      size: full
      background-color: (200, 200, 200)
      type: B
      parts:
        B0:
          text: "F-GTAS"
          color: grey
          font-size: 56
          dataref-rpn: 1
        B1:
          text: "D-AVZE"
          color: grey
          font-size: 56
          dataref-rpn: 1
```

## Annunciators Rendering

![Annunciator Buttons Redenring](https://github.com/devleaks/cockpitdecks/blob/main/docs/images/ab-example.png?raw=true)

## Guards

Guards are little protections on top of some buttons to prevent pushing them inadvertently.

![Guards](https://github.com/devleaks/cockpitdecks/blob/main/docs/images/guards.png?raw=true)

Cockpitdeck has added a few guard design but gards are currently not used in practice.
(They currently can only be open on first press to free the button access.
They cannot be closed from the deck.
They can only be closed by pressing the appropriate area on the screen
with the mouse pointer.)

