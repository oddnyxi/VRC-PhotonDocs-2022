# Camera indicators

[Event index](../../README.md)

The camera indicator is a child of the player view at `UserCameraIndicator/Indicator`. The client shows or hides that object using [event 6](../events/006-processevent.md). It updates the pose through [event 7](../events/007-unreliableserialization.md). A second [Instantiate](../events/202-instantiate.md) is unnecessary.

![Camera lifecycle](../images/cameras.svg)

## Late arrivals

When the client receives [PastEvents](../events/003-pastevents.md), it answers with [SyncFinished](../events/005-syncfinished.md). If the indicator is active, `ShowCameraTo` sends the visibility call to the requester alone. This explains a visibility call in a log even when the camera owner never toggled it.

## Reading a movement frame

The reader requires at least 62 bytes, the player view and a first pose at offset 21. It reads a second pose at 39. The writer changes bytes 21–37 and preserves the second pose. The receiving game's interpretation of pose A as the camera is inferred. The local check compares both positions against the indicator transform while the avatar stands still.

## Source

- `Client/Mono/bots/Core/CameraHelper.cs` — Visibility, TryReadMovement, Put, ShowCameraTo
- `Client/Mono/bots/Core/LocalBot.cs` — OnEvent
- `Client/Mono/src/World/CameraCheck.cs` and `Client/Mono/CAMERAS.md`
