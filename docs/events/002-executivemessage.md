# ExecutiveMessage · 2 (`0x02`)

[Event index](../../README.md) · [Message format](../protocol/message-format.md)

The server sends the reason as a string. In the supplied server, `dismiss` schedules the connection close 500 ms later. That delay belongs to the server implementation. The message itself contains no timer.

[ExecutiveAction](033-executiveaction.md) uses a dictionary for moderation state.

![ExecutiveMessage fields](../images/002-executivemessage.svg)

## References

- [ExecutiveMessage](https://github.com/OptoCloud/VRC-PhotonDocs/tree/master/ExecutiveMessage)
- `game_server.cc · dismiss`
- `game_server_vrchat.cc · server_event`
