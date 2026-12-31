# SyncFinished · 5 (`0x05`)

[Event index](../../README.md) · [Message format](../protocol/message-format.md)

Marks the end of the history requested by [PastEvents](003-pastevents.md). The client writes an explicit null. It then checks whether an existing [camera indicator](../protocol/cameras.md) should be visible to the new actor.

![SyncFinished fields](../images/005-syncfinished.svg)

## References

- [SyncFinished](https://github.com/OptoCloud/VRC-PhotonDocs/tree/master/SyncFinished)
- `LocalBot.cs · OnEvent`
- `CameraHelper.cs · ShowCameraTo`
