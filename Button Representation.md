The Representation of a button determine how it will be displayed on the deck device.
The representation depends on the capabilities of the button on the deck. There is a list of valid representations or a given button on a deck. A image or icon cannot be displayed on a LED-only button.

The first attribute mentioned in each section below determines the type of Representation (`icon`, `text`, `multi-icons`, etc.) If no Representation is found, a warning message is reported and the button is assumed having no representation. For example, a X-Touch Mini slider has no representation.
If more than one represetation is found, a warning message is reported and the button does not render anything.

# Common Attributes

## Managed
`managed: dataref-path`
Path to a dataref that is interpreted to determine whether the value is managed.
If the value is *managed*, the value can be displayed in an alternative way depending on the options value.
`options: dash=4`: Represent managed value by a set of `-`. Default is 3 dashes.
`options: dot`: Represent managed value by a single dot `•`.

## Guarded
`guarded: dataref-path`
Path to a dataref that is interpreted to determine whether the button or key is guarded (protected against unintentional use). If *guarded*, it can be displayed in an alternative way depending on the options value.
`options: guard-cover`: Protects the button with a full red cover (this is the default).
`options: guard-grid`: Protects the button with a see-through grid.
(Other types of guards can be designed if necessary.)

Guarded buttons or keys need to be pressed twice to activate, the first activation lifts the guard, the second one acts normally. It currently is not possible to replace the guard, the usual 3D-cockpit animation need to be used to reposition the guard. (We may add a longpress activation to close the guard later if asked to do so.)

# Icon
`icon: ICON_FILE_NAME`
An image file is loaded on the deck key if it is capable of displaying images.

# IconText
`text: "SOME\nTEXT"`
An image file is created with a uniform background color and text laid over.

## Attributes
`texbcolor: lime`
Background color of the image or icon where the text is displayed.
`text-*: value`
Values for font, font size, color, and position of the text on the image.

# MultiIcons
```yaml
multi-icons:
  - ICON_FILE_1
  - ICON_FILE_2
```
Multiple icon files are displayed according to some rules.
For example, for an OnOff activation type there may be two icons for On and Off positions; for a UpDown activation type, there may be one icon for each stop position.

# IconAnimation
```yaml
icon-animation:
  - ICON_FILE_1
  - ICON_FILE_2
```
Multiple icon files are displayed in sequence automagically when the button is On.

## Attributes
`icon-off: ICON_FILE_NAME`
The icon to display when the button is Off.

# IconSide
`icon-side: ICON_FILE_NAME`
An IconSide is a special icon for LoupedeckLive devices, used on either side of the main panel. IconSide have particular display capabilities to cope with their specific, particular sizes, and their position that allow to display information regarding the nearby encoders.

# LED
`led: led
Turns a single LED light On or Off depending on the button's value.

# ColoredLED
`led: colored`

## Attributes
`color: orange`

Turns a single LED light On or Off depending on the button's value. The color of the LED is determined by the color attribute.

# MultiLEDs
`led: multi-leds`
MultiLeds are LED-based display that use more than one LED for reporting information.
X-Touch Mini encoders, for example, are surrounded by 11 LED that can be lit individually.

## Attributes
`led-mode: fan` or `led-mode: 2`; name or number
Valid modes are:
0. Single
1. Trim
2. Fan
3. Spread

# Annunciator
Annunciators are special type of button display. There is a [[Annunciator|dedicated page]] for them.

```yaml
annunciator:
  text: "MASTER\nWARN"
  color: red
  font: DIN Condensed Black.otf
  text-size: 72
  dataref-rpn: AirbusFBW/MasterWarn
  options: blink
```

# Switch
A Switch is a drawing of a two or three-way switch on an image key.
Switches are often used by OnOff activations.
They can be used in replacement of an icon.

## Attributes

Ticks are marks on the side of the switch to label corresponding positions.

```
    switch:
      switch-style: 3dot
      tick-underline: true
      tick-label-size: 36
      tick-label-font: DIN Bold
      tick-labels:
        - "ON"
        - "MID"
        - "OFF"
    options: 3way,horizontal

```

### Options
`options: 3way`
Defines a switch with 3 positions.
`options: horizontal`
Draws and manipulates the switch horizontally rather than vertically.
`options: hexa`
Draws an hexagonal base to mimic Airbus switch inserts and fixation.

# Circular-switch
A Circular Switch is a multi-way rotating knob used to represent a rotation switch. It is displayed on an image key. Circular switches are often used by UpDown activation to cycle and bounce through the set of all possible values.
They can be used in replacement of an icon.

```
    circular-switch:
      switch-style: normal
      down: 20
      left: 20
      tick-from: 135
      tick-to: 315
      tick-space: 20
      tick-underline-width: 12
      tick-color: red
      tick-underline-color: red
      needle-color: lime
      needle-length: 130
      tick-labels:
        - "0"
        - "1"
        - "2"
        - "3"
        - "4"
        - "5"
```

## Attributes

# Representation Validity
Each Representation has a `is_valid()` method that checks whether all necessary attributes or parameters are avaialble to it. If th validity function fails, a warning is reported and the button us not rendered.
Each Representation also has a `inspect()` method that explains what it displays. The keyword used to describe the representation is `what`.