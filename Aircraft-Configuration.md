For a given aircraft used in X-Plane, Streamdecks will try to locate a folder named `esdconfig` in the X-Plane aircraft folder.
If it finds such a folder, it will load its configuration and the configuration of all Stream Decks from that folder.

The `esdconfig` folder [contains](https://github.com/devleaks/streamdecks/wiki/Streamdecks-Reference#directory-structure):
1. A [global option file named](https://github.com/devleaks/streamdecks/wiki/Streamdecks-Reference) named `config.yaml`
1. A folder `icons` containing all image icons
1. An optional folder `fonts` containing all additional (custom) fonts to display texts on buttons
1. One or more folders for each Stream Deck configuration, called a Layout folder.
   The name of a Layout folder is also the name of that Layout.


