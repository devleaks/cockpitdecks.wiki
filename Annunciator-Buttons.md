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

# Annunciator Parts

An annunciator button can be split into up to four "parts" that behave independently.
There are 6 possible configuration for parts.

- A configuration is a single annunciator part.
- B and C configuration have 2 independent parts, either vertically or horizontally split.
- D and E configuration have 3 independent parts.
- F configuration has 4 independent parts, 2 horizontally, 2 vertically.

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

Specifies the button `type` for the button.

To define a annunciator button type, the following types of annunciator buttons are provided:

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