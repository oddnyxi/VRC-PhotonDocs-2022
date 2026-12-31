# RatelimitUpdate · 35 (`0x23`)

[Event index](../../README.md) · [Message format](../protocol/message-format.md)

The archived format allows an array of affected actor numbers. The supplied server emits a null value every second immediately after [InterestManagement](008-interestmanagement.md). An explicit null still occupies one parameter.

![RatelimitUpdate fields](../images/035-ratelimitupdate.svg)

## References

- [RatelimitUpdate](https://github.com/OptoCloud/VRC-PhotonDocs/tree/master/RatelimitUpdate)
- `game_server_vrchat.cc · tick`
