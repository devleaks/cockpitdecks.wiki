Buttons can be assigned one or more representation.

The simplest representation is a static icon image.
Each icon is a square PNG image. 128x128 is sufficient for all decks (as of 2022).
(Internally, cockpitdecks normalizes icon sizes to 256x256 pixels for sharper images.)
Decks will resize the image to the appropriate size for the device. (Size is different for different deck model.)

In addition to the icon, a label may be laid over the image.
It is possible to control the label text, font, size, color and position (lateral left, center, right, vertical top, middle, bottom or image).

The text of a label can be staticly defined in the configuration of the button or variable through some dataref values and formating.

The rendering of a button has two phases:

1. Selection of an icon
1. Labeling

The selection of the icon may be a complex process that involves a lot of the button's attributes.
Label can also be quite complex, depending on the needs of the display.

# The `render` Function

When the appearance of a button changes, its `render` function is called
to provoke the rendering of the button on the deck's display.

THe deck then fetches necessary information from the button (icon image with label, etc.)
and send the collected information to the device for display.

# Icon Selection

## Single Icon Button

For single icon button, the selection is straightforward since the only icon available will be used.

## Multi-Icon Button

When a button has two or more icons, there is a process that ultimately returns the icon's index to use.
If there are three icons, there is a procedure that returns 0, 1, or 2.

The procedure that returns 0, 1, or 2 is called `get_image` and places the icon to use in the Button's `key_icon` attribute.

The behavior of the `get_image` procedure varies with the type of the button.

# Labelling

Labelling is a complex process used to lay text over the icon image.
Text can either be simple static text, or a more complex dynamic text that varies with the values of one or more underlying datarefs.

## Label

In its simplest form, labeling simply overlay the text of the label attribute,
taking into account label size, color, and position.

## Display Value

Alternatively, the label is provided by a procedure called `get_label`.
The behavior of the `get_label` procedure varies with the type of button.

The label may contain direct references to dataref values:
```
label: ${sim/cockpit2/radios/actuators/com1_frequency_hz_833}
```
displays the COM1 frequency as a label.

The label may also contain the `${dataref-rpn}` keyword to display the value of the `dataref-rpn` attribute (after its evaluation):
```
label: ${dataref-rpn} mBar
label-format: "{: 4.0f}"
dataref-rpn: ${sim/cockpit/misc/barometer_setting} 33.8639 *
```
displays the barometric pressure as a label, rounded to millibars.
