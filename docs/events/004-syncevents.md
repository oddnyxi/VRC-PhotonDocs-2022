# SyncEvents · 4 (`0x04`)

[Event index](../../README.md) · [Message format](../protocol/message-format.md)

The master returns stored events to the requesting actor during initial synchronization. The server guard allows larger batches here. The available reader does not establish the internal record format. A completion message can arrive without a batch.

![SyncEvents fields](../images/004-syncevents.svg)

## References

- [SyncEvents](https://github.com/OptoCloud/VRC-PhotonDocs/tree/master/SyncEvents)
- `guard.cc · inspect`
- `LocalBot.cs · OnEvent`
