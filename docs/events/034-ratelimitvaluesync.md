# RatelimitValueSync · 34 (`0x22`)

[Event index](../../README.md) · [Message format](../protocol/message-format.md)

On entry the server sends a dictionary keyed by event code. Each value gives a count per second. The table describes client configuration. The server maintains its own counters. [Event 35](035-ratelimitupdate.md) carries periodic status.

![RatelimitValueSync fields](../images/034-ratelimitvaluesync.svg)

## References

- [RatelimitValueSync](https://github.com/OptoCloud/VRC-PhotonDocs/tree/master/RatelimitValueSync)
- `game_server_rooms.cc · limits`
- `codes.h · kRateLimits`
