# Message types

The HiveMind can be seen as a global Mycroft bus shared across devices, but not everyone gets every message!

Messages consist of 2 parts, a `message_type` and a `payload`.

The `message_type` defines how the message is routed. Each node may ignore specific `message_type`s (either globally or per client) depending on its configuration.

The payload can be another `HiveMessage`, a Mycroft `Message`, or even binary, depending on the `message_type`.

- [Message types](#message-types)
  * [Shared Bus](#shared-bus)
  * [Broadcast](#broadcast)
  * [Escalate](#escalate)
  * [Propagate](#propagate)

#### Shared Bus

`SHARED_BUS` is single hop and flows from `slave -> master`

the master passively monitors everything going on the slave `mycroft-core` instance's `messagebus`

in the case of terminals, messages of the type `BUS` are injected in their master, these will also be forwarded as `SHARED_BUS` to the next master

![](https://raw.githubusercontent.com/JarbasHiveMind/HiveMind-core/dev/resources/shared_bus.gif)


#### Broadcast

`BROADCAST` is multi-hop and flows from `master -> slave `

Send message to all of the recipient's slaves ("send the message down")

![](https://raw.githubusercontent.com/JarbasHiveMind/HiveMind-core/dev/resources/broadcast.gif)

#### Escalate

`ESCALATE` is multi-hop and flows from `slave -> master`

Send message up the authority chain, never to a slave ("send the message up")

![](https://raw.githubusercontent.com/JarbasHiveMind/HiveMind-core/dev/resources/escalate.gif)


#### Propagate

`PROPAGATE` is multi-hop and flows both from `master -> slave` and `slave -> master`

Send message to all your direct connections ("send the message everywhere")

![](https://raw.githubusercontent.com/JarbasHiveMind/HiveMind-core/dev/resources/propagate.gif)

