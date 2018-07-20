### Episode

An ordered set of order book events sent by Bitfinex Raw Book interface to update local copy of order book maintained by the client. Except for the first episode (so called episode '0') it starts from order removal events followed by order addition/change events. Episode '0' contains only  addition events.

### Period

A period is an interval between two consecutive episodes. The period starts from the first episode's addition/change events and ends with removal events of the next episode. Thus 'before period starts' refers to the moment after removal events but before addtion/change events. 

### Snapshot

A set of consecutive episodes starting from episode '0' (so called 'initial snapshot' of Raw Book interface) 

