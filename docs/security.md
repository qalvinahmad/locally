# Security

[Back to the README](../README.md)

## What the server can see

| Data | Seen by the hub |
|---|---|
| File and clipboard content | No |
| Room code | No |
| A room identifier derived from the code | Yes |
| Device name and type | Yes, in memory while connected |
| Network address | Yes, as with any website |

The room code sits after the `#` in the link. Browsers do not send that part to a server.

## How devices trust each other

- A room code holds 60 random bits.
- Each device derives a key from the code and signs its connection messages with it (HMAC-SHA256).
- The signature covers the fingerprint of the encrypted connection. A hub that does not know the code cannot pose as another device.
- Messages with a wrong signature are dropped.

## What to keep in mind

- **Anyone with the code can join**, send files and receive what you copy. Share it only with people you trust, and make a new room if it leaks.
- Devices in one room can see each other's network address.
- On a laptop, content that a password manager marks as secret is not sent. A password copied from elsewhere is. Turn clipboard sync off in rooms you share with others.
- Received file names are stripped of folder paths, and data beyond the announced size is refused.

Locally has not had an independent security review.

## Report a problem

Write to alvin@alvinahmad.dev, or open an issue if the problem is not sensitive.
