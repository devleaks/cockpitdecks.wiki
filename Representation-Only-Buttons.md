A Button with no activation is a special button that does nothing when pressed.
However, it can be used to display a status or some information if its representation on the deck allows it.

# Actions
A display only button has no action associated with it.
However, if it has some interaction mechanism (push, turn, slide...), its activations are logged, registered, and an internal state is maintained, as for any other button.

# Representation
A display only button builds its representation from one or more dataref value returned by X-Plane and/or from some internal status variable values.

## Single Dataref Value
### Binary Status
In its simple form, the status of a display only button representation is deduced from the value of a single dataref. If the value of the dataref is zero, the representation is OFF, otherwise, it is ON.

```
    dataref: sim/cockpit/autopilot/airspeed_is_mach
    multi-icons:
      - SWITCH_ROUND_TOP
      - SWITCH_ROUND_BOT
```

The first icon of the multi-icons attribute is used when OFF, the second when ON. A special dedicated `icon-off` can be used.

### Continuous Range Status
The status of a button is deduced from the value of either a single dataref, or a dataref-rpn expression.
Ranges are used as buckets to determine in which range/bucket the value falls. Then, the number index of the range, starting with 0, is used to determine which icon to display.
There must be a matching number of ranges and icons.

```
    multi-icons:
      - ICON_S
      - ICON_M
      - ICON_L
    ranges:
      - [0..2[
      - [2..8]
      - ]8..10]
```

## Multiple Dataref Values
A Representation is driven by a single final value. However, it is possible to compute that final value form a list of dataref values and operations. This is done through a `dataref-rpn` attribute.
-rpn stands for [Reverse Polish Notation](https://en.wikipedia.org/wiki/Reverse_Polish_notation), a method to write and execute operations on values.
It is intimidating at first to write RPN formula, but once a user get use to it, it actually is equaly easy to write RPN formula and formula with parenthesis.
In a nutshell, rather than writing
`(8 / 2) + (4 × 5)`
in RPN, we write
`8 2 / 4 5 * +`

This formula simply returns the value of a dataref:
```
dataref-rpn: ${sim/cockpit/misc/barometer_setting}
```

Here is an example of a formula that computes the pressure in Système International millibars from pressure in inches of mercury:

```
dataref-rpn: ${sim/cockpit/misc/barometer_setting} 33.8639 *
```


# DataButton
A DataButton is a particular case of a display only button.
A DataButton displays four informations:
1. A single letter or icon from a character font, (we can use icon fonts,)
2. A value, the trend of the value (rising, decreasing)
3. A unit text (static)
4. An optional percentage bar of the value relative to a 100% value
5. A small text string (typically ~20 characters maximum) called the bottom line.

```
  - index: 4
    name: Fuel Level
    type: data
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
      dataref-rpn: ${sim/aircraft/fuel_level} 10 *
      bottomline: Go Faster
```

It aims at providing a dashboard-like single value highlighted in a deck key image, very much like common web dashboards.

![[https://raw.githubusercontent.com/devleaks/cockpitdecks/main/i/dashboard.png]]

# WeatherButton
The WeatherButton is a special data button that displays METAR information in a small, graphical representation.

```
  - index: 8
    name: METAR
    type: weather
    station: OTHH
    label: "Current Weather"
    label-position: ct
```

![[https://raw.githubusercontent.com/devleaks/cockpitdecks/main/i/weather.png]]

> [!NOTE]
> Currently, the station is hardcoded in the deck configuration file.
> Later it will fetch the airport closest to the aicraft when the WeatherButton is pressed.