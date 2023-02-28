
# X-Plane Dataref

A «dataref» is the name of a value used by the X-Plane simulator.

The value can be a string, integer, or float value, either a single value or an array of (same type of) values A dataref has a name to access it. Names are organized in a folder-like structure (using `/` separator). Some datarefs are only readable (read-only), some other can be written and modified by developers.

Examples

| Dataref name                       |Value| Description                                                                     |
| ---                                |---| ---                                                                             |
| sim/cockpit/misc/barometer_setting | Float |Value of the atmospheric pressure at the aircraft location in inches of mercury |

There are thousands of datarefs in a running instance of X-Plane. Datarefs drive everything in the simulator.

Cockpitdecks allows you to fetch those dataref values through the UDP protocol or directly through the plugin. We can then use those values to determine what needs to be displayed on decks we control. We can either use an image that represent the dataref value, to reflect a state for example, or we can display the value of the dataref directly.

Th explore datarefs, there is a handy X-Plane plugin called [DataRefTool](https://datareftool.com).

# Colors

[Color names](https://stackoverflow.com/questions/54165439/what-are-the-exact-color-names-available-in-pils-imagedraw) are those of python package Pillow.

# Number Formatting

Cockpitdecks uses the same convention as [python number to text formatting](https://docs.python.org/3/library/string.html#format-examples).

# Yaml
All configuration files are Yaml formatted. Yaml is simple, structured, and readable.
Yaml is loaded and interpreted by the python Yaml loader. User must be aware that some *keywords* are sometimes interpreted by the loader. To prevent this interpretation, keywords should be placed between quotes.
For example:
`variable: on`
will be interpreted as boolean value *true*.
`variable: "on"`
will be interpreted as string `on`.
The following keywords have been noticeably discovered:
on, off, true, false, yes, no (all mapped to Boolean values True or False).



