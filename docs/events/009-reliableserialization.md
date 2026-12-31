# ReliableSerialization · 9 (`0x09`)

[Event index](../../README.md) · [Message format](../protocol/message-format.md)

The event monitor displays **Synced data**. The registry calls it `ReliableData`. Uses include avatar parameters, Udon variables and initial object state. The client preserves reliability for this stream. The guard can recognize a view ID at the start of a byte array, but the rest depends on the synchronized object.

![ReliableSerialization fields](../images/009-reliableserialization.svg)

## References

- [ReliableSerialization](https://github.com/OptoCloud/VRC-PhotonDocs/tree/master/ReliableSerialization)
- `LocalBot.cs · frame forwarding`
- `src/Server/Wire.cs · event labels`
- `guard.cc · inspect`
