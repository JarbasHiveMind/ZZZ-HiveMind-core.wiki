HiveMind is a suite of programs and thin clients that distribute an instance of Mycroft. One AI, many devices.

A Hive is defined by providing at least one instance of HiveMind-core, which is most commonly run as companionware alongside Mycroft-core. It and nodes like it can serve as a Hive's "brain." In a tree diagram, the node is at the top.

A node is any device or software client connected to a Hive.

While a node is serving as a Hive's "brain," it is referred to as that Hive's master node.

Nodes can have clients of their own. A specific node and all its clients, including clients of clients, constitute a cluster. Clusters within clusters are called subclusters.

A satellite is a node with I/O capabilities, such as the HiveMind Voice Satellite, our reference implementation for a voice client.

A slave is a node with limited functionality, which cannot issue instructions. Examples include sensors, displays, buttons, or, in software terms, echo clients and connection testers.

My AI's name is John and yours is Jane and we share a house, and therefore most of the IoT stuff in the house. We proceed to call the house George and connect John and Jane to it, We want John and Jane both to behave as if they were George, all three have to exist as persistent instances of mycroft

Since you can "cut" a hive at any time, and create 2 hives, auto discovery is used to allow your home to always unify into a single Hive

Mycroft-core is running in many nodes and is redundant, you strap your PAN to the house that's technically two hives, and will revert to ordinary behavior when yourcroft is cut off from the hive, by extension when i get home from work, and John nests beneath George, they're still "the same" two hives, just nested




