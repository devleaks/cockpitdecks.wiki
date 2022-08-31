Streamdecks uses a single `config.yaml` file to configure all Stream Deck devices usable by X-Plane.

## Configuration File

The file named `config.yaml` in the folder esdconfig is used to assign layouts to decks.

The YAML file may contain all of the following paramters:

- name (optional, for documentation purpose): The name of the configuration.
- aicraft (optional, for documentation purpose): The name of the aicraft for which this configuration is done.
- version (optional, for documentation purpose): The version of the configuration.
- decks (mandatory): A list of deck configuration.

## Deck configuration

A deck configuration contains the following parameters:

- serial (mandatory): The serial numbber of the deck
- name (optional): A name for the deck
- layout (optional): The name of the layout for the deck, if not specified, the default `layout` name is used.
- brightness (optional): The brightness of the backlit deck display
- default-label-font (optional): name of the font to be used for label when not specified, otherwise arial.ttf will be used.
- default-label-size (optional): size of the label
- default-label-position (optional): position of the label
  (`l`eft, `c`enter, `r`ight, `t`op, `m`iddle, `b`ottom, example: `cm` (center, middle))


## Directory structure

The esdconfig folder content is organized as follow:

```
MyPlane
  ⊢ esdconfig
    ⊢ config.yaml
    ⊢ icons
    ⊢ fonts
    ⊢ layout1
    ...
    ⊢ layoutN
      ⊢ page1.yaml
      ⊢ page2.yaml
```