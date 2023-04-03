The Cockpit is the container entity of Cockpitdecks. For a given aircraft, it locates deck definitions, loads them and prepares each deck for use with X-Plane.

# Configurations

Decks are particular to an aircraft. Cockpitdeck will look for a folder named `deckconfig` in the folder of that aircraft.

Cockpidecks will first look for a file named `config.yaml` in the `deckconfig` folder. In that file, Cockpitdecks will find all decks connected to the system and available to it. It will also find a few global parameters.

Cockpidecks will also look for a file named `secret.yaml` in the `deckconfig` folder. In that file, Cockpitdeck will find information such as the serial numbers of the deck devices used. Serial numbers are sometimes needed to distinguish all decks of a similar type.

Configuration files for decks are all Yaml-formatted files.

```
XPlaneAircraftFolder
  (...)
  ⊢ deckconfig
    ⊢ config.yaml
    ⊢ secret.yaml
    ⊢ icons
    ⊢ fonts
    ⊢ resources
      ⊢ config.yaml
    ⊢ docs
    ⊢ layout1
      ⊢ config.yaml
      ⊢ page1.yaml
      ⊢ page2.yaml
      ...
    ...
    ⊢ layoutN
      ⊢ page1.yaml
      ⊢ page2.yaml
      ...
```

The  `deckconfig` folder contains the following files and sub-folders:
### Icons
Folder containing all icon images. Images should be in JPEG or PNG format. Typical icon size is 256 × 256 pixels, RGB(A).
### Fonts
Folder containing all fonts used and referenced inside Cockpitdecks.
Typical fonts include standard, formal font like DIN, icon fonts like FontAwesome or WeatherIcon font, or fancier font like 7-bar LED fonts.
### Resources
Resources are other images, and texts used in Cockpitdecks
### Docs
Docs folder may contain documentation files, like explanatory images, and descriptive texts. Simpler text or markdown files are preferred.
### Layout Folders
Following the above folder, there will be one folder per layout for a deck.
![[Layout folders|Layout]] are explained separately.

# Config.yaml File

The file named `config.yaml` in the `deckconfig` folder contains declarations for each ![[deck|Deck]] that will be used and global, aicraft-level attributes.

```
# Definition of decks for Toliss A321
#
aicraft: Toliss A321
decks:
  - name: XPLive
    type: loupedeck
    layout: live
    brightness: 70
# This is at global level
default-wallpaper-logo: logo.png
default-icon-color: (94, 111, 130)
default-label-color: white
default-label-font: DIN.ttf
default-label-size: 14
cockpit-color: lightblue
```

## Attributes
The parameters apply to all decks for the given aircraft.

### aircraft
Optional information. The name of the aircraft for this set of deck.

### cockpit-color
Color for the cockpit. This color is used as the default background color for icons.

### default-wallpaper-logo
Name of image file, located in the icon folder, to be loaded when the deck is not used.

### default-*
Name of default values of several parameters, defined at the aircraft-level. These values will be used for all missing values. They can be raffined at Layout and Page level if necessary.
If no aircraft-level global parameter values are not provided, Cockpitdecks will use its own internal default values.

### decks
A list of deck structure, one per ![[deck|Deck]].

# Secret.yaml File
The secret.yaml file contains the serial numbers of your connected decks.
If you have more than one deck of the same type (i.e. two Streamdecks, two X-TouchMini, etc.) this file is mandatory to distinguish between the two physical devices. Otherwise, it is optional.

```
# My decks and their serial numbers.
# Format:
# DeckName: Serial number
# DeckName must match name given in config.yaml.
XPLive: AAA0000000000000000000A0000
```



> [!SUMMARY]
> In summary, a Cockpit is defined for a given X-Plane aircraft.
> A Cockpit contains one or more Decks. Each Deck represent a physical deck device used to interect with X-Plane. A Deck is assigned a Layout. A Layout is a collection of Pages. Each Page defines what knobs and buttons on the physical deck do, when they are turned or pushed, and what information they displays in return (through images or LEDs), information extracted from X-Plane data and behavior.
> 