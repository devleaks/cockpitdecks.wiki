A few set of special buttons are dynamically drawn based on attributes.
Attributes are numerous to allow for design flexibility, however default values will always provide a usable representation.

The idea of drawn buttons came after the flexibility discovered when designing [[Annunciators|Annunciator]]. All annunciators are drawn buttons: Texts, frames, basic icons…

# Switch
A Switch is a drawing of a two or three-way switch on an image key.
Switches are often used by On/Off activations.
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

Switches, Circular Switches, and Push Switches have numerous attributes in common to control their appearance. See Circular Switches for a list.

### Switch Model
![[https://raw.githubusercontent.com/devleaks/cockpitdecks/main/i/switches.png]]

### Switches as Drawn
![[https://raw.githubusercontent.com/devleaks/cockpitdecks/main/i/switches-design.png]]
### Options
`options: 3way`
Defines a switch with 3 positions.
`options: horizontal`
Draws and manipulates the switch horizontally rather than vertically.
`options: hexa`
Draws an hexagonal base to mimic Airbus switch inserts and fixation instead of a round base (default).
`options: invert`
Inverts On and Off positions.

# Circular Switch
A Circular Switch is a rotating knob/switch used to represent a rotation switch. It is displayed on an image key. Circular switches are often used by Up/Down activation to cycle and bounce through the set of possible values.
They can be used in replacement of multi-icons.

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
Button-size
Button-stroke-color
Button-fill-color
Button-underline-color
Button-underline-width
Needle-color
Needle-width
Needle-underline-color
Needle-underline-width
Stops
Tick-labels
Label-font
Label-color
Label-size
Tick-color
Tick-width
Thik-underline-color
Thik-underline-width
Label-space
Thik-Space
Top, bottom, left, right

### Circular Switch Models

![[https://raw.githubusercontent.com/devleaks/cockpitdecks/main/i/circular-switches.jpg]]

### Circular Switches as Drawn
![[https://raw.githubusercontent.com/devleaks/cockpitdecks/main/i/rotating-selector-design.png]]
![[https://raw.githubusercontent.com/devleaks/cockpitdecks/main/i/circular-switches.png]]
# Push Button
`button-size`
`button-color`
`button-off-color`
`witness-fill-color`
`witness-stroke-color`
`witness-stroke-width`

A PushButton is a simple button that can be used to trigger a command. It can be On or Off, and it's state can be reflected graphically by adjusting its color for instance.

### Push Button Models

### Push Bottons as Drawn
![[https://raw.githubusercontent.com/devleaks/cockpitdecks/main/i/knobs-design.png]]
# Data
A DataButton is a particular case of a display only button.
![[https://raw.githubusercontent.com/devleaks/cockpitdecks/main/i/data.png]]
A DataButton displays four informations:
1. A single letter or icon from a character font, (we can use icon fonts,)
2. A value, and optionally the trend of the value (rising, decreasing, statuquo)
3. A unit text (static)
4. An optional percentage bar of the value relative to a 100% value
5. A small text string (typically ~20 characters maximum) called the bottom line.

```
  - index: 4
    name: Fuel Level
    type: none
    label: Fuel
    label-size: 10
    label-position: ct
    data:
      icon-name: "gas-pump"
      data: 75.4256
      data-format: "{:02.0f}"
      data-font: DIN Condensed Light
      data-size: 24
      data-unit: "%"
      data-progress: 100
      data-trend: 0
      dataref-rpn: ${sim/aircraft/fuel_level} 10 *
      bottomline: Go Faster
```

Data button representation aims at providing a dashboard-like single value highlighted in a deck key image, very much like common web dashboards.

![[https://raw.githubusercontent.com/devleaks/cockpitdecks/main/i/dashboard.png]]


# Aircraft

The aircraft representation displays the name of the aircraft (ICAO type designator) located in the following dataref: `sim/aircraft/view/acf_ICAO`. All 4 (or more) characters are fetched and displayed in the icon.

The representation attribute is
```
    aircraft:
      text-font: B612-Bold
      text-size: 32
```

If a `set-dataref` is present, the aircraft representation increases the value of that dataref by one each time the aircraft name changes in the `sim/aircraft/view/acf_ICAO`. This can be used by other button to be notified of an aircraft or aircraft model change.

# Weather

(Please refer to the dedicated [[Weather Representation|Weather]] page.)

## METAR
The WeatherButton is a special data button that displays METAR information of the station closest to the aircraft in a small, iconic representation.

```
  - index: 8
    name: METAR
    type: weather
    station: OTHH
```
![[https://raw.githubusercontent.com/devleaks/cockpitdecks/main/i/weather.png]]

## TAF

(To do. Cycle through forecast each time button is pressed.)

## Current X-Plane Weather

### Region


### Aircraft
