The Cockpit is the highest level entity that contains all decks usable by X-Plane.

When the pilot selects an aircraft in X-Plane,
Cockpit will locate all deck configurations in the aicraft folder
and render Pages and Buttons on each deck.

Cockpit also contains global configuration and options and orchestrate all decks.

In addition to global parameters, Cockpit contain all individual
- [Streamdeck](https://github.com/devleaks/streamdecks/wiki/Streamdeck)s
- [Loupedeck](https://github.com/devleaks/streamdecks/wiki/Loupedeck)s
- [XTouchMini](https://github.com/devleaks/streamdecks/wiki/XTouchMini)s

Each of these devices perform actions when their buttons, knobs, or sliders are activated.
The action they perform is defined in [Layout Folder](https://github.com/devleaks/streamdecks/wiki/Layout-(Folder))s.

The Cockpit delegates execution of commands
to a [XPlane](https://github.com/devleaks/streamdecks/wiki/XPlane) entity responsible
for executing actions in XPlane simulator.
There are currently 2 versions of the XPlane entity:

1. XPlaneUDP performs actions through the UDP port of XPlane. In this case, Cockpitdecks can run on a remote computer.
1. XPlaneSDK performs actions thought X-Plane SDK. In this case, Cockpitdecks must be installed as a XPPython3 plugin.

## Overall Architecture

![Setup](https://github.com/devleaks/cockpitdecks/blob/main/docs/images/setup.png?raw=true)

## Cockpitdeck Internal Architecture

![Architecture](https://github.com/devleaks/cockpitdecks/blob/main/docs/images/cockpitdecks.drawio.png?raw=true)