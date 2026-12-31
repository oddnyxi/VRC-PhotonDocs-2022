# ExecutiveAction · 33 (`0x21`)

[Event index](../../README.md) · [Message format](../protocol/message-format.md)

The server sends two forms of subtype 21. On entry, the recipient gets lists of actors who blocked or muted them. A single-actor update instead includes the actor number and two booleans. The direction matters when reading a log. These flags describe the other actor’s settings toward the recipient.

| Byte key | Initial snapshot | Individual update |
|---|---|---|
| 0 | Type 21 | Type 21 |
| 1 | Absent | Actor number |
| 10 | Block list, int[] | Blocked, bool |
| 11 | Mute list, int[] | Muted, bool |

The server checks permissions separately for other actions. The table applies only to state notifications.

![ExecutiveAction fields](../images/033-executiveaction.svg)

## References

- [ExecutiveAction](https://github.com/OptoCloud/VRC-PhotonDocs/tree/master/ExecutiveAction)
- `game_server_vrchat.cc · introduce, tell_moderation, refresh_identity, asked`
