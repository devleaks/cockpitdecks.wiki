When using streamdecks through the UDP interface, streamdecks uses python `threading.Thread`.

When using streamdecks as a XPPython3 plugin, there is a little limitation:
A Python `threading.Thread` cannot call a X-Plane SDK function.
(Ugly things happen, from unresponsive X-Plane to crash to desktop.)
For repetitive calls, X-Plane SDK functions need to be called from flight loops.

When using streamdecks as a XPPython3 plugin, to work around this limitation,
we decompose streamdecks key monitoring in two monitoring loops.

The first loop, provided by StreamDeck module using regular set key callback from a python `threading.Thread`,
copies key state to streamdecks, no X-Plane SDK call.

The second one, provided by streamdecks when used as a plugin,
is a flight loop that monitors copied key states (by the first loop)
and does the processing, including calling X-Plane SDK functions.

(Yet, another alternative when using streamdecks as a XPPython3 plugin would be to call X-Plane SDK functions
through commands only using UDP, but this is limited to commands only.)


## Notes

streamdecks is this software.

StreamDeck is a python module that interfaces to Elgato Stream Deck devices through HIDAPI.
