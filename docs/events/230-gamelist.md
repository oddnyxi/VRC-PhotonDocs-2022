# GameList · 230 (`0xE6`)

[Event index](../../README.md) · [Message format](../protocol/message-format.md)

After lobby entry, the server lists visible rooms compatible with the session. The outer hashtable maps room names to property tables.

![GameList fields](../images/230-gamelist.svg)

## References

- `game_server.cc · lobby handling`
- `game_server_rooms.cc · write_game_list`
