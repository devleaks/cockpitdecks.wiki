The XPlane entity is responsible for executing actions in XPlane simulator.
There are currently 2 versions of the XPlane entity:

1. XPlaneUDP performs actions through the UDP port of XPlane. In this case, Cockpitdecks can run on a remote computer.
1. XPlaneSDK performs actions thought X-Plane SDK. In this case, Cockpitdecks must be installed as a XPPython3 plugin.

The following picture explains the two versions of the XPlane entity that relays
deck actions to X-Plane commands.

![Setup](https://github.com/devleaks/cockpitdecks/blob/main/docs/images/setup.png?raw=true)

In the first case, the UDP version requires a XPPython3 plugin (provided with this software)
to enable long press command, not accessible through UDP.


# X-Plane UDP Interface


# X-Plane SDK Interface

