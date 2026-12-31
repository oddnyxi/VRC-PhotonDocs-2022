# UserRecordUpdate2 · 42 (`0x2A`)

[Event index](../../README.md) · [Message format](../protocol/message-format.md)

The archive dates this variant to build 1169. The supplied server handles it alongside event 40. No distinct field layout is evident here. The server combines permitted extra properties with the profile returned by the API. If any properties changed, it sends [PropertiesChanged](253-propertieschanged.md) to the room.

![UserRecordUpdate2 fields](../images/042-userrecordupdate2.svg)

## References

- [UserRecordUpdate2](https://github.com/OptoCloud/VRC-PhotonDocs/tree/master/UserRecordUpdate2)
- `game_server_vrchat.cc · asked, update_record`
