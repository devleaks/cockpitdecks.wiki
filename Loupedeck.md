The Loupedeck entity define a LoupdeckLive devices and its specificities.

A Loupedeck device has

 - 8 fixed buttons,
 - 6 rotating knobs that can be pushed
 - a continuous surface (480 x 270 pixels) segmented in 2 vertical screens on the side, and 12 segmented "keys" in the middle.

In addition, the LoupedeckLive can vibrate.

To address these specificities, there are additional attributes available for the deck
and specific Button types.

## LoupedeckLive Attributes

## Loupedeck Page Attributes

X-side-icon
X-side-color
X-side-text (top, center, bottom)

where X = left or right.

center-background-image

## LoupedeckLive Buttons

### Button

A LoupedeckLive Button materialize the buttons at the bottom of the deck, numbered "circle" and then 1 to 7
for a total of 8 buttons. For each button, the color can be set.
Button can be pressed and released.

### Knob

A Knob Button materialise LoupedeckLive lateral knobs.
Knobs can be both pushed and rotated.

### Side

Side buttons materialize left and right side large buttons. They are regular push buttons, however,
they accept up to 3 labels in front of each knob.

### Swipe

(Currently not implemented.)

#### Continous Swipe

(Currently not implemented.)

### Vibrate

Vibrate is a display-only "button".
It is not rendered on screen.
It is "rendered" through vibrations.

The main component of a Vibrate Button is the dataref.
When the dataref value changes, the button vibrates.

The pattern of vibration can either be fixed (the same for all activation),
or selected based on dataref, or datarefs values.
