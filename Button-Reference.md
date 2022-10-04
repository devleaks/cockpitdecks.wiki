# Button

A Button must have the following attributes:
1. A type
1. An index number (i.e. its position on the Deck)

Optionnaly, a button may have the following optional attributes:
1. A name
1. A label (and label attributes such as label-font, label-size, label-position)
1. A icon
1. Options (a comma separated list of keywords, or keyword=value)

Other attributes (mandatory and optional) vary with the Button type.

### Button Index

The button index is a numeric integer value that determines where the button will be rendered on the Stream Deck device.
Index starts with 0 up to the number of keys of the device minus one.
Indices run from the top left corner of the device, to the bottom right one, one row (larger number of columns) at a time.

If the index of a button is out of the range of valid values, a warning is issued and the button's definition is ignored.

If a button has already be defined at the same index on the same page, a warning is issued and the button's definition is ignored.


### Button Type

Button types are defined by:
1. What the do (command to execute)
1. How the key is pressed (simple press, or "long", continuous press of the button)
1. What they display (simple icon, multiple icons, data value...)

Currently, the following button types are:
1. Page
1. Push (i.e. single key press)
1. Dual
1. Updown
1. Reload

They will be detailed below.

Optionnally, buttons may contain the following attributes:

### Name

Name of the button, used for debugging. Friendlier than the index.
Button name should be unique for a given page.

```
name: AUTO_PILOT_SWITCH
```

If no name is supplied, a button receives the name `btn-{index value}`.

### Label

Label of the button.

If present, the label will be laid over the icon.
```
label: Auto Pilot
```

A Label can contain one or more references to a dataref.
The label need to be formatted like this:
```
label: Current value: ${sim/aircraft/position/latitude}
label-format: "{3.6f}"
```

The `label-format` is a python format string. The dataref value will be supplied to it like
```
"{3.6f}".format( dataref_value )
```

If more than one dataref is present in the label, each dataref can be formatted individually
but in this case, there must be a matching number of datarefs in the label and number of formats supplied
```
label: lat: ${sim/aircraft/position/latitude}, lon: ${sim/aircraft/position/longitude}
label-format:
  - "{3.6f}"
  - "{3.6f}"
```
(2 formats for 2 datarefs.)
If no format is supplied, the value of the dataref is printed with default format.

Optionnaly, the label may have the following additional attributes:

#### Label Size

Size of the label, an integer value for the pixel size of the font.

```
label-size: 14
```

#### Label Font

Font name to be used for label.

```
label-font: LCD.ttf
```

#### Label Color

Color of the font for label.

```
label-color: red
```

#### Label Position

A two-letter code to justify the label on the key.
The first letter indicates horizontal justification: Left, Center, or Right.
The second letter indicates vertical justification: Top, Middle, or Bottom.

```
label-position: rb
```

#### Options

The option attribute is a comma-separated list of options.
An option can either be a switch type value (present or not) like so:
```
options: highlight,show_map
```

or a name=value pair like so:
```
options: quantity=5,stops=4
```

Options are used internally by buttons.

### Icons

Buttons have two attributes where we can point at icon files.

Icon should be in PNG format. It is not necessary to specify the file name extension.

#### (Unique) Icon

It its simplest form, a button has one icon that is displayed on the Stream Deck key image.
The button never changes. A label can be laid over.

```
icon: BUTTON_IMAGE
```

#### Multi-icons

A button can also have an ordered list of icons attached to it.
In this case, the button has an algorithm to determine which icon in the list will be used for display.

```
multi-icons:
  - BUTTON_ON
  - BUTTON_OFF
```

#### Uniform Color Icon

If the icon attribute is not present and the icon-color attribute is present,
a uniform color icon will be generated. Color should be presented as a tuple of (red, green, blue)
intensities between 0 and 255.

```
icon-color: (200, 0, 0)
```

#### Airbus Icon

Airbus cockpit button follow a standard presentation (across all aircrafts).
There is a special icon type to draw those buttons on the fly (!) with proper illumination, color, and settings.
Please refer to [this page](https://github.com/devleaks/cockpitdecks/wiki/Button-Airbus) for details.

#### Icon Selection Process

When a data ref value changes, the button get notified of the change and receives the new value.
Buttons keep a local copy of dataref values of interest to it (for label, or icon selection).

Technically speaking, the button must compute the index (an integer value between 0 and `number-of-icons` - 1),
of the icon it will use.

A button will use the following algorithm to determine the icon to use (its index).

##### Counter

If a button has set the option `counter`, the value that will be used is the number of times the button has been pressed
since Streamdecks started. Depending on this value, the icons will cycles between all icons supplied in multi-icons.

##### Bounce

If a button has set the option `bounce`, the value that will be used will cycle up and down: 0-1-2-1-0-1-2...

##### Single Dataref

If there is a single dataref referenced, it will use the value of the dataref to determine which icon to load.

If the dataref does not return an index value, you must supply a little formula that will compute the
index value from the dataref value.

For exemple, if a dataref returns 0 when it is OFF, and 0.3 when it is ON, you will need aa little formula like:
```
floor( 3 * dataref_value + 0.5 )
```
(More about formulae below.)

##### Multiple datarefs

If there are more than one dataref necessary to compute the state of a button, we will use a formula
to combine all datarefs and supply the necessary index value. (A single-dataref buttons can also use the formula.)

The formula is a text string attribute `dataref-rpn`.

The formula is a [reverse polish notation](https://en.wikipedia.org/wiki/Reverse_Polish_notation) formula
using very simple math functions: +, -, ×, /, ceil, floor.
In the formula, we can use ${dataref-name} to refer to the value of a dataref.

Adds dataref A value to dataref B value:
```
dataref-rpn: ${A} ${B} +
```

Adds floor(3 * dataref A value) to floor(4 * dataref B value):
```
dataref-rpn: ${A} 3 * floor ${B} 4 * floor +
```
RPN avoids complications caused by grouping parenthesis.

# Page Button

The page type button is used to load another page of buttons on the Stream Deck device.

#### Name

The name attribute of a page button is mandatory and  must match the name of the page
that will be loaded.

Example of page type button:
```
index: 4
type: page
name: AUTO_PILOT_SWITCH
```

When button at index 4 will be pressed, page named `AUTO_PILOT_SWITCH` will be loaded.

# Reload Button

The Reload button is a utility button.

When pressed, it the whole aicraft Streamdecks configurations and attempts to show the pages that
were shown before the reload on each deck.
It is mainly used by designer to speed up development and testing of buttons and pages.

# None Button

The None Button is for display only. It has no action attached to it.
It can be pressed a thousand times, it won't do anything.

# Push Button

A `push` is the most common type of button and performs an action each time it is pressed.

A `push` button has the following mandatory parameters:

#### Command

The `command` is the X-Plane command that is executed when the button is PRESSED.


# Dual Button

A Dual Button is similar to a Push button, however, it has 2 commands: The first one is activated when the button is PRESSED, the second one is activated when the button is RELEASED.

A `dual` button has the following mandatory parameters:

#### Command

If a single command is supplied, the command `command/begin` will be executed when pressed,
and `command/end` will be executed when released.

If two commands are supplied, the first one will be used when pressed,
and the second one where released.

# Updown Button

An `updown` button is used when command "cycles" back and forth between two limits.
For example, a updown command varies like so: 0-1-2-3-2-1-0-1-2-3-2-1...
