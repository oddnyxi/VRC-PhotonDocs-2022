# PastEvents · 3 (`0x03`)

[Event index](../../README.md) · [Message format](../protocol/message-format.md)

A joining actor asks the room master for history. The reply can include [SyncEvents](004-syncevents.md) before [SyncFinished](005-syncfinished.md). The supplied client response goes directly to completion and then refreshes camera visibility.

![PastEvents fields](../images/003-pastevents.svg)

## References

- [PastEvents](https://github.com/OptoCloud/VRC-PhotonDocs/tree/master/PastEvents)
- `LocalBot.cs · OnEvent`
