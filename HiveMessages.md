
# Message types

The hivemind can be seen as a global mycroft bus shared across devices, but not everyone gets every message!

Messages consist of 2 parts, a `message_type` and a `payload`.

The `message_type` defines how the message is routed, each node may ignore 
specific `message_type` globally/per client depending on configuration


#### Broadcast

propagate message to all slaves, "send the message down"

![](https://raw.githubusercontent.com/JarbasHiveMind/HiveMind-core/dev/resources/broadcast.gif)

#### Escalate

Send message up the authority chain, never to a slave, "send the message up"

![](https://raw.githubusercontent.com/JarbasHiveMind/HiveMind-core/dev/resources/escalate.gif)


#### Propagate

Send message to all slaves and masters, "send the message everywhere"

![](https://raw.githubusercontent.com/JarbasHiveMind/HiveMind-core/dev/resources/propagate.gif)

