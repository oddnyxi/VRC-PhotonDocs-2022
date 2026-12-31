# PropertiesChanged · 253 (`0xFD`)

[Event index](../../README.md) · [Message format](../protocol/message-format.md)

The target identifies whose properties changed. The sender identifies who issued the change. In a profile refresh the sender is zero and the target is the player. Operation 253 uses a separate message type.

![PropertiesChanged fields](../images/253-propertieschanged.svg)

## References

- `game_server_rooms.cc · property changes`
- `game_server_vrchat.cc · update_record`
