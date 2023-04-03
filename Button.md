A *button* is the general term for a key, knob, or slider cursor on a deck.
On a given deck, each element that can be pressed, turned, or slid is a *button*.
The Button Definition is a list of parameters that describe what the button will do and how it will be represented in the deck. Here is an example of button definition:

```
buttons:
  - index: 2
    name: MASTER WARNING
    type: push
    command: sim/annunciator/clear_master_warning
    annunciator-animate:
      text: "MASTER\nWARN"
      text-color: firebrick
      text-font: DIN Condensed Black.otf
      text-size: 72
      dataref: AirbusFBW/MasterWarn
      animation-speed: 2.0
```

The following section describe common button definition attributes.
The button *Activation* page describes attributes specific to button activation: What a button will trigger or do when used.
The button *Representation* page describes attributes specific to the display of the button on the deck.

# Button (Common) Attributes

## Button Index
Each «Button» on a deck is designated by its ![[Index|Button Index]].
On a given Page, the Index of a button must be unique on that Page since it addresses a very precise key, knob or slider on the deck.
Depending on the model of deck, buttons have  ![[coded named index|Button Index]].
On a simple deck with a number of similar keys, the index of a button is its ordering number: 0, 1, 2... until the number of keys is reached. On a more complex deck, with button and knobs, knobs may be indexed with name like knob0, knob1, knob2... until the number of knobs is reached.
The Index of a button is a mandatory parameter of the Button definition. There is no default value.

## Button Name
Optional. A button can be named.
The name of a button on a page must be unique. If more than one button have the same name, an error is reported and the definition of the button is ignored.
If no name is provided, a unique, long, technical name is created from deck name, page name, and index.

## Button Type
Mandatory. The type of a button defines what the button will do and how it will be used.

The ![[button activation|Button Activation]] describe button-type specific attributes. In other words, depending on the value of the type attribute, other button defining attributes will be expected.

## Button Label
The label of a button is a short reminder of what the button does. The text of the label is laid over the button image if any. The labelling of a button uses the following attributes:

```
    label: SHORT TITLE
    label-color: white
    label-size: 24
    label-font: Seven Segment.ttf
    label-position: ct
```

Note: The Button Label should not be confused with Button Text. The Label exist for all buttons, and is displayed according to its attributes if the underlying button is capable.
The Button Text is a text that is part of the Button display.

#### Label Color
See ![[Colors|Cockpitdeck Resources#Colors]].

#### Label Font
See ![[Fonts|Cockpitdeck Resources#Fonts]].

#### Label Size
In pixels. Internally, Cockpitdecks uses 256 × 256 pixel images.

#### Label Position
The position of the label is a 2 letter code:
1. l, c, or r for left, center, or right-justified on the image (horizontal alignment),
2. t, m, or b, for top, middle, or bottom of the image (vertical alignment).

## Text Substitution
In button text values, it is possible to use subsitution of coded string:
- `${dataref-path}` is replaced by the scalar value of the dataref pointed by `dataref-path`.
- `${formula}` is replaced by the value computed in the `formula` .
- `${state:name}` is replaced by the scalar value of the button' state `name`.
~~- `${button:full-button-name:variable}` is replaced by the scalar value of the button' value or state `name`. The full button name is `Cockpitdecks/deck-name/page-name/button-name:button-variable` where button variable is the name of the button internal variable (like `activation_count`). If button variable is omitted, the button current value is substituted.~~
Note: A Text string value is not a formula and is not evaluated. Above strings are simply substituted.)

# Button Value
A Button has a value that is maintained and used mainly for representation.
Please head ![[here|Button Value]] for glory details about a button's value computation.

## Button Initial Value
A Button can force its first, initial value to set its startup or original state.

```
	initial-value: 2
```

This value is assigned as the button's current value on startup.
In case of a Button with multiple values, each value has a independant `initial-value` attribute it is own attribute section.

# Button State
Each button maintain its internal state: How many times it is pressed, released, turned clockwise or counter-clockwise, what is it current value, its previous, or last value. State information can be used by Button designer to control the button behavior and its representation.

1. activation_count (number of time button was pressed.)
2. current_value
3. previous_value
*(more to come formally. Please refer to button activations, each activation type returns its own set of status values.)*


# Button Activation

The `type` attribute of a button determine ![[how the button will behave|Button Activation]], what it will do when pressed, turned or slid.

# Button Representation

The representation of a Button determine ![[how and what the button will display|Button Representation]] on the deck device. This depends on the capabilities of the button on the deck: LED, image, colored led button, sound...
The representation of a button is determined by *the presence of a special attribute in the definition of the button*.
For example, if a button definition contains an attribute named `annunciator`, the button representation will be an [[Annunciator]]. A button can only define one representation in its definition. Otherwise, a warning is reported and the button is ignored.

# Button Validity

Each button has a validity function that ensures that all necessary attributes are provided in its definition. If a button is not valid, its activation function will never be triggered. If its representation is not valid, it will not be rendered on the deck.
If a button's activation is not valid, a small red triangle appears in the lower right corver of the key icon. A small red triangle also appears in the lower right corver of the key icon if Cockpitdecks suspect the button is not fully defined, like a placeholder button.

# Button Description and Inpection

Each button has an `describe()` method that prints in plain English what the button does and what it renders on the deck.

Each button has an `inspect()` method that exposes internal values and state.
The inspect method takes one parameter that determine what is displayed when invoked.

These methods can be invoked from the ![[Inspect|Button Activations for Developers#ButtonInspect]] button.

