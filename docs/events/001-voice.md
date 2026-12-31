# Voice · 1 (`0x01`)

[Event index](../../README.md) · [Message format](../protocol/message-format.md)

The first eight bytes identify the speaker and timestamp the packet. Each following frame has a separate sequence number and byte count. The reader advances by the declared length to find the next frame. A packet can carry several 20 ms Opus frames.

![Voice fields](../images/001-voice.svg)

## References

- [Voice](https://github.com/OptoCloud/VRC-PhotonDocs/tree/master/Voice)
- `Audio/VoicePacket.cs · Write, validation`
- `Dialect.cs · Voice`
