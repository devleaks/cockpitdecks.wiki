The following resources are common to all buttons.

# Colors
Color can either be expressed by their name, as defined in the Python PILLOW package, or by a tuple of 3 or 4 values, representing red, green, blue, and optionally the transparency.
All values should be in the [0..100] range. For transparency, 0 means transparent, 100 means opaque.

```
    icon-color: (100, 40, 40)
    label-color: darkorange
    text-color: blue
```

# Fonts
Font files need to be placed in the `deckconfig/fonts` folder.
Font files must be either Truetype fonts (TTF) or Opentype fonts (OTF).
The name of the file is used to designate the font.
Fonts are loaded on start up.

```
	text-font: DIN Condensed Black.otf
```

Cockpitdeck comes with a few fonts appropriate for aeronautical use: Standard formal fonts like DIN, fancier fonts like LED fonts, icon fonts like font-awesome and weather-icon.
For Truetype font, it is not necessary to add the `.ttf` extension. For Opentype fonts it is necessary to add the `.otf` extension.

# Icons
Icon image files need to be placed in the `deckconfig/icons` folder.
Image files must be either JPEG images (JPG, JPEG) or Portable Network Graphic (PNG).
The name of the file is used to designate the icon.
Icons are loaded on start up, uniformly resized and cached for faster successsive starts.
Typical icon size should be (square) 128 to 256 pixels. Internally, Cockpitdeck use 256 pixel icons. Icons are resized to the deck requested size upon display.

```
	icon: OFF_WHITE_FRAMED
```

# Resources
Resources are in the `deckconfig/resources` folder.
A few wallpaper images are used for display on idle deck.

# Documentation
Documentation of the aircraft decks can be placed in the folder `deckconfig/docs` or in the folder  `deckconfig/resources` in a textual form (including markdown), or as PDF.
