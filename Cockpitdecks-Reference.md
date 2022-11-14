On start, Cockpitdeck will search for a folder named `deckconfig`
in the X-Plane aircraft folder currently in use.

When the X-Plane player changes aircraft,
Cockpitdeck unloads the previous aircraft configuration and loads the new one.

# Directory Structure

The `deckconfig` folder content is organized as follow:

```
AicraftXPlaneFolder
  ⊢ deckconfig
    ⊢ config.yaml
    ⊢ icons
    ⊢ fonts
    ⊢ resources
    ⊢ docs
    ⊢ layout1
    ...
    ⊢ layoutN
      ⊢ page1.yaml
      ⊢ page2.yaml
```

# Configuration File

Cockpitdecks uses a single `config.yaml` file to configure all devices usable by X-Plane.
The file is located directly in the `deckconfig` folder.
The file is used to assign layouts to decks.

The YAML file may contain the following parameters:

- name (optional, for documentation purpose): The name of the configuration.
- aicraft (optional, for documentation purpose): The name of the aicraft for which this configuration is done.
- version (optional, for documentation purpose): The version of the configuration.
- decks (mandatory): A list of deck configuration.

```
# Definition of decks for Toliss A321
#
aicraft: Toliss A321
decks:
  (... see below ...)
# This is at global level
default-wallpaper-logo: logo.png
default-icon-color: (94, 111, 130)
default-label-color: white
default-label-font: DIN.ttf
default-label-size: 14
```

The `decks` attribute contains one or more deck configurations.

## Deck Configuration

A deck configuration contains the following parameters:

- serial (mandatory): The serial number of the deck, used to refer to it without ambiguity,
- name (optional): A name for the deck
- layout (optional): The name of the layout for the deck, if not specified, the default `layout` name is used.
- brightness (optional): The brightness of the backlit deck display
- default-label-font (optional): name of the font to be used for label when not specified, otherwise arial.ttf will be used.
- default-label-size (optional): size of the label to be used for label when not specified,
- default-label-position (optional): position of the label to be used for label when not specified
  (`l`eft, `c`enter, `r`ight, `t`op, `m`iddle, `b`ottom, example: `cm` (center, middle))

```
decks:
  - name: XPDeckXL
    layout: sd32
    type: streamdeck
    brightness: 70
    default-label-font: DIN Bold.ttf
    default-label-size: 16
  - ... (... more decks ...)
```
