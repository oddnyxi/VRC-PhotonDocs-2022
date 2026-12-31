# UserRecordUpdate · 40 (`0x28`)

[Event index](../../README.md) · [Message format](../protocol/message-format.md)

The client uses an empty hashtable to request a refresh after a profile change. The server combines permitted extra properties with the profile returned by the API. If any properties changed, it sends [PropertiesChanged](253-propertieschanged.md) to the room.

![UserRecordUpdate fields](../images/040-userrecordupdate.svg)

## References

- [UserRecordUpdate](https://github.com/OptoCloud/VRC-PhotonDocs/tree/master/UserRecordUpdate)
- `game_server_vrchat.cc · asked, update_record`
- `LocalBot.cs · profile refresh`
