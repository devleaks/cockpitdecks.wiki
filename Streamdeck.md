A Streamdeck represents a physical Elgato Stream Deck device for use with X-Plane.

A Streamdeck can be named to address it. It also contain Stream Deck specific parameters.

It is designated by its serial number.

```
aicraft: Toliss A321
decks:
  - name: XPDeck
    type: streamdeck
    layout: layout15
    brightness: 80
    default-label-font: DIN Medium.ttf
    default-label-size: 13
  - name: XPDeckXL
    layout: pma32
    type: streamdeck
    brightness: 70
    default-label-font: DIN Bold.ttf
    default-label-size: 16
```

In the file secret.yaml:

```
# My decks and their serial numbers.
# Format:
# DeckName: Serial number
# DeckName must match name given in config.yaml.
XPDeck: AA00L0000000
XPDeckXL: CL00L0A00000
```

## Custom Attributes

A Stream Deck has the following custom attributes:

1. brightness: The overall brightness of the backlit LED
1. default-label-font: default font for deck labels
1. default-label-size: default text size for deck labels (in pixels)
