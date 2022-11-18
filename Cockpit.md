The Cockpit is the highest level entity that contains all decks usable by X-Plane.

When the pilot selects an aircraft in X-Plane,
Cockpit will locate all deck configurations in the aicraft folder
and render Pages and Buttons on each deck.
Cockpit orchestrate all decks and contains global configuration and options.

Cockpit contain all individual configurations for
- [Streamdeck](https://github.com/devleaks/streamdecks/wiki/Streamdeck)s
- [Loupedeck](https://github.com/devleaks/streamdecks/wiki/Loupedeck)s
- [XTouchMini](https://github.com/devleaks/streamdecks/wiki/XTouchMini)s

Each of these devices perform actions when their buttons, knobs, or sliders are activated.
The action they perform is defined in [Layout Folder](https://github.com/devleaks/streamdecks/wiki/Layout-(Folder))s.

## Interaction with X-Plane: How Commmands are Executed

Cockpit delegates execution of commands
to a [XPlane](https://github.com/devleaks/streamdecks/wiki/XPlane) entity responsible
for executing actions in XPlane simulator.
There are currently 2 versions of the XPlane entity:

1. XPlaneUDP performs actions through the UDP port of XPlane. In this case, Cockpitdecks can run on a remote computer.
1. XPlaneSDK performs actions thought X-Plane SDK. In this case, Cockpitdecks must be installed as a XPPython3 plugin.

The following picture explains the two versions of the XPlane entity that relays
deck actions to X-Plane commands.

![Setup](https://github.com/devleaks/cockpitdecks/blob/main/docs/images/setup.png?raw=true)

## Cockpitdeck Internal Architecture

The following pictures the different entities used by Cockpitdeck, their organization,
and all relations between them.

![Architecture](https://github.com/devleaks/cockpitdecks/blob/main/docs/images/cockpitdecks.drawio.png?raw=true)