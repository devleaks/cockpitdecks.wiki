A Button must have the following attributes:
1. A type
1. An index number (i.e. its position on the Deck)

Optionnaly, a button may have the following optional attributes:
1. A name
1. A label (and label attributes such as label-font, label-size, label-position)
1. A icon
1. Options (a comma separated list of keywords, or keyword=value)

Other attributes (mandatory and optional) vary with the Button type.

Button types are defined by:
1. What the do (command to execute)
1. How the key is pressed (simple press, or "long", continuous press of the button)
1. What they display (simple icon, multiple icons, data value...)

Currently, the following button types are:
1. Page
1. Single (i.e. single key press)
1. Toggle
1. LongPress
1. Display

## Page

The page type button is used to load another page of buttons on the Stream Deck device.

For page type button, the name attribute is mandatory and  must match the name of the page
that will be loaded.

Example of page type button:
```
  - index: 4
    type: page
    name: next_page
    icon: folder
    label: Next Page
```

When button 4 will be pressed, page named `next_page` will be loaded.

## Single

## Toggle

## Lonng press

## Display

