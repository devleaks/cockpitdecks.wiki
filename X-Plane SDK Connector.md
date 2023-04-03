Installation of Cockpitdecks as a X-Plane XPPython3 Plugin has limtations.

X-Plane uses  internal scheduling mechanisms called *the flight loop* or *the draw loop*. No process or code inserted in those loop can "block", it would immediately crash X-Plane to desktop.

Cockpitdecks uses asynchronous mechanism through publish/subscribe queues to deal with those constraints.

There are two main loops.

The first loop deals with devices. When a device (deck) report an activation, it enqueues it into a Activation queue and no other processing occurs.

The second loop deals with dataref values. It monitors dataref values periodically, and when a value has changed, it enqueues the chnge into a Dataref Value Change queue.

Cockpitdecks works from outside those two loops. It connects to both queue and perform the actual actions depending on the event received on those queues.