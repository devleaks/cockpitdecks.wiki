A Deck represents a physical deck device connected to the computer, be it a
- Elgato Stream Deck, 
- Loupedeck Loupedeck Live, or
- Berhinger X-Touch Mini,
a device that will be used to interact with the X-Plane flight simulator.

A Deck is a container for Pages, each [[Page]] will define the set of buttons on the deck device, what each button does when pressed or turned, and how it will appear on the deck device.
The collection of pages that can be installed on a deck is called the [[Layout]] of the deck.

In addition to the Pages it contains, a Deck defines deck-level attributes, such as the overall brightness of the device, or how to fill unused or undefined buttons.

# Definition
Decks are declared in the `config.yaml` file in the `deckconfig` folder in the `decks` attribute. The `decks` attributes contains one or more decks as defined by the following attributes:

## Deck Attributes

`name: StreamdeckMK2`
Mandatory. Name of the deck.
`type: streamdeck`
Optional. Type of deck. The type of a deck is found automagically.
`layout: sd15`
Optional. Name of the layout for this deck. Default to `default`.
`brightness: 80`
Optional. Overall brightness of deck. Default to 100%.
`default-label-font: DIN Medium.ttf`
Optional. Default font to use for deck. Default to DIN, which is provided wth Cockpitdecks.
`default-label-size: 13`
Optional. Default label size. Cockpitdecks manipulates icon 256x256 pixels.
`default-homepage-name`
Optional. Default page name in layout. Default to `index`.

# Deck Layout
The [[Layout]] is a collection of ![[Pages|Page]] that will be used and displayed on the deck device.
A Layout is a folder in the `deckconfig` folder.

```
XPlaneAircraftFolder
  (...)
  ⊢ deckconfig
    ⊢ icons
    ⊢ fonts
    ⊢ layout1
      ⊢ config.yaml
      ⊢ page1.yaml
      ⊢ page2.yaml
      ...
    ...
```

The deck definition should contain a `layout` attribute that indicates which layout will be used for that deck. The default layout name, if not indicated is `default`. If no layout is found for the deck, a default, minimal layout is created.
A layout is a collection of pages. A deck can display different pages. On a given page, it is possible to assign a button to « change page », to load another page.
