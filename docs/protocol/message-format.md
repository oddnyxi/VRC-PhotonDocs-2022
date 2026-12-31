# Message format

[Event index](../../README.md)

Read the message type before interpreting the code. These offsets start at the decoded Photon message after transport processing.

![Message fields](../images/message-format.svg)

| Header in hex | Meaning |
|---|---|
| `F3 02 FD` | RaiseEvent operation. Parameter 244 selects the event. |
| `F3 04 FD` | PropertiesChanged event. Parameter 251 contains the changes. |
| `F3 04 08` | InterestManagement event. The server sends an actor list. |

In a typical delivered event, key 245 carries data and key 254 identifies the sender. The actor-only form omits 245. An explicit null at 245 still counts as a parameter. Room notifications use their own keys.

The count covers the outer parameters only. For example, an ExecutiveAction notification can have two outer parameters even when the dictionary inside 245 has four entries. If a key repeats, the supplied parser returns its last occurrence.

Source files include `message.h`, `message.cc`, `codes.h` and `game_server_rooms.cc` under `Photon/src/photon/`.
