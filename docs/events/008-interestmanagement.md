# InterestManagement · 8 (`0x08`)

[Event index](../../README.md) · [Message format](../protocol/message-format.md)

The direction determines the ID type. The archived client format groups a view ID with two settings bytes. Their individual meanings remain unknown. The server response lists actor numbers.

The supplied server builds a fresh list from everyone present except the recipient. It sends the list on joins, departures and once per second. With actors 2, 5 and 9 present, actor 5 receives 2 and 9 in unspecified order. This implementation does not apply the two settings.

![InterestManagement fields](../images/008-interestmanagement.svg)

## References

- [InterestManagement](https://github.com/OptoCloud/VRC-PhotonDocs/tree/master/InterestManagement)
- `game_server_vrchat.cc · send_interest, tick, asked`
- `game_server_rooms.cc · announce_leave`
