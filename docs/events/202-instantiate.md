# Instantiate · 202 (`0xCA`)

[Event index](../../README.md) · [Message format](../protocol/message-format.md)

The 2022 player spawn is a hashtable with byte keys. The client caches the spawn for later arrivals. Its three view IDs cover the player, voice and body. [Camera visibility](../protocol/cameras.md) uses an existing child object.

![Instantiate fields](../images/202-instantiate.svg)

## References

- [Instantiate](https://github.com/OptoCloud/VRC-PhotonDocs/tree/master/Instanciate)
- `Dialect.cs · Spawn`
- `LocalBot.cs · Spawn`
