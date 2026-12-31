# OwnershipTransfer · 210 (`0xD2`)

[Event index](../../README.md) · [Message format](../protocol/message-format.md)

In the client’s room synchronization path the master describes one view at a time. Element zero identifies the view and element one identifies its owner. The same actor can own several views.

![OwnershipTransfer fields](../images/210-ownershiptransfer.svg)

## References

- [OwnershipTransfer](https://github.com/OptoCloud/VRC-PhotonDocs#events)
- `LocalBot.cs · GiveViews`
