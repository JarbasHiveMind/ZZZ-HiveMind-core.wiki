# Message types

The HiveMind can be seen as a global Mycroft bus shared across devices, but not everyone gets every message!

Messages consist of 2 parts, a `message_type` and a `payload`.

The `message_type` defines how the message is routed. Each node may ignore specific `message_type`s (either globally or per client) depending on its configuration.

The payload can be another `HiveMessage`, a Mycroft `Message`, or even binary, depending on the `message_type`.

- [Message types](#message-types)
  * [Broadcast](#broadcast)
  * [Escalate](#escalate)
  * [Propagate](#propagate)


#### Broadcast

Send message to all of the recipient's slaves ("send the message down")

![](https://raw.githubusercontent.com/JarbasHiveMind/HiveMind-core/dev/resources/broadcast.gif)

#### Escalate

Send message up the authority chain, never to a slave ("send the message up")

![](https://raw.githubusercontent.com/JarbasHiveMind/HiveMind-core/dev/resources/escalate.gif)


#### Propagate

Send message to all your direct connections ("send the message everywhere")

![](https://raw.githubusercontent.com/JarbasHiveMind/HiveMind-core/dev/resources/propagate.gif)

