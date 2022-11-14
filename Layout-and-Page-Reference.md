# Layout Folder

A Layout is a folder directly located under the `deckconfig` folder.

When a deck is defined in the global config.yaml file,
the `layout` attributes has the name of the Layout folder to use.

```
decks:
  - name: XPDeckXL
    layout: sd32
```

If no layout folder is supplied, the default folder name `default` is used.
If the layout folder is not found, an error is reported and the deck is not loaded.

There is no global configuration for a Layout.

The layout folder contains one or more YAML files
that are each interpreted as layout Pages.

If no page is found in the layout folder a default page is loaded which show a logo.
The only active button is the first button available (top most, left most button).
It is assigned the default function to toggle X-Plane Map display on or off.

# Page

A Page is a YAML file that contains definition of all buttons rendered on that page.

A Page definition may contains the following attributes:
1. name: The name of the page. If the name of the page is not supplied as a YAML attribute,
   the file name is used as the name of the page.
1. buttons: An array of button definitions
1. includes: The name of another page, all buttons of that other page will be included on the current page.

```
name: Index
buttons:
   (... button definitions ...)

includes: otherpage
```

