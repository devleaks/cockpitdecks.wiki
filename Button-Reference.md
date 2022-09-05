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

#### Button Index

The button index is a numeric integer value that determines where the button will be rendered on the Stream Deck device.
Index starts with 0 up to the number of keys of the device minus one.
Indices run from the top left corner of the device, to the bottom right one, one row (larger number of columns) at a time.

If the index of a button is out of the range of valid values, a warning is issued and the button's definition is ignored.

If a button has already be defined at the same index on the same page, a warning is issued and the button's definition is ignored.


#### Button Type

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

Optionnally, buttons may contain the following attributes.

#### Name

Name of the button, used for debugging. Friendlier than the index.
Button name should be unique for a given page.

```
name: AUTO_PILOT_SWITCH
```

#### Icon

Unique icon used to represent the button.

If no icon is supplied, the default icon is used.

```
icon: BUTTON_ON
```

Icon should be in PNG format. It is not necessary to specify the file name extension.

#### Label

Label of the button.

If present, the label will be laid over the icon.

Optionnaly, the label may have the following additional attributes:

```
label: Auto Pilot
```

#### Label Size

Size of the label, an integer value for the pixel size of the font.

```
label-size: 14
```

#### Label Position

A two-letter code to justify the label on the key.
The first letter indicates Left, Center, or Right.
The second letter indicates Top, Middle, or Bottom.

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

# Page Button

The page type button is used to load another page of buttons on the Stream Deck device.

#### Name

For page type button, the name attribute is mandatory and  must match the name of the page
that will be loaded.

```
name: AUTO_PILOT_SWITCH
```


Example of page type button:
```
  - index: 4
    type: page
    name: next_page
    icon: folder
    label: Next Page
```

When button at index 4 will be pressed, page named `next_page` will be loaded.

# Reload Button

The Reload button is a utility button.
When pressed, it the whole aicraft Streamdecks configurations and attempts to show the pages that
were shown before the reload on each deck.
It is mainly used by designer to speed up testing of buttons and pages.

# Push Button

