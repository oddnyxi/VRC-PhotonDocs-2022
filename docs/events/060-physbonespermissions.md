# PhysBonesPermissions · 60 (`0x3C`)

[Event index](../../README.md) · [Message format](../protocol/message-format.md)

The archived format uses account IDs in the client list. Pausing interactions leaves that list empty unless self-interaction is enabled, in which case only the local account remains. The server reply contains nested integer arrays. Their indexing is unresolved. The supplied server reserves this event but has no corresponding reply writer.

![PhysBonesPermissions fields](../images/060-physbonespermissions.svg)

## References

- [PhysBonesPermissions](https://github.com/OptoCloud/VRC-PhotonDocs/tree/master/PhysBonesPermissions)
- `codes.h · only_from_server`
- `game_server_vrchat.cc · asked`
