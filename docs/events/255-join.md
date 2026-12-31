# Join · 255 (`0xFF`)

[Event index](../../README.md) · [Message format](../protocol/message-format.md)

The join event announces the new actor to the room. The joining client separately receives an operation response with room properties. The event carries just the joining actor’s properties alongside the roster.

![Join fields](../images/255-join.svg)

## References

- `game_server_rooms.cc · join handling`
