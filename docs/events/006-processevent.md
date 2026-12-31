# ProcessEvent · 6 (`0x06`)

[Event index](../../README.md) · [Message format](../protocol/message-format.md)

The event monitor calls this **Game call**. The RPC writer stores a target path and method name separately. Each string starts with a 16-bit byte length. The argument section carries a count followed by typed values. This describes the RPC variant only.

For [camera indicators](../protocol/cameras.md), the target ends in `UserCameraIndicator/Indicator` and `ChangeVisibility` takes a boolean. A method name alone does not establish the target.

![ProcessEvent fields](../images/006-processevent.svg)

## References

- [ProcessEvent](https://github.com/OptoCloud/VRC-PhotonDocs/tree/master/ProcessEvent)
- `Rpc.cs · Write, Text`
- `CameraHelper.cs · Visibility`
- `src/Server/Wire.cs · event labels`
