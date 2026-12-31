# Leave · 254 (`0xFE`)

[Event index](../../README.md) · [Message format](../protocol/message-format.md)

The inactive flag distinguishes temporary absence from departure. The server includes a replacement master only when the election changes the master and a successor exists.

![Leave fields](../images/254-leave.svg)

## References

- `game_server_rooms.cc · announce_leave`
