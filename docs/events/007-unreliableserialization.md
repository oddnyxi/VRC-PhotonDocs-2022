# UnreliableSerialization · 7 (`0x07`)

[Event index](../../README.md) · [Message format](../protocol/message-format.md)

The movement writer describes a 198-byte player frame for 2022.2.1. Offsets below start at the first byte of the decoded data array. Each pose contains three 32-bit position components followed by five bytes of packed rotation. The [camera reader](../protocol/cameras.md) recognizes a specific two-pose layout. Other serialized objects can differ.

![UnreliableSerialization fields](../images/007-unreliableserialization.svg)

## References

- [UnreliableSerialization](https://github.com/OptoCloud/VRC-PhotonDocs/tree/master/UnreliableSerialization)
- `Dialect.cs · MoveCode`
- `CameraHelper.cs · TryReadMovement, Put`
- `guard.cc · movement_ok`
