# How Locally works

[Back to the README](../README.md)

```mermaid
sequenceDiagram
    participant A as Laptop
    participant H as Hub
    participant B as Phone
    A->>H: Join room
    B->>H: Join the same room
    H-->>B: The laptop is here
    B->>H: Signed offer
    H->>A: Signed offer
    A->>H: Signed answer
    H->>B: Signed answer
    A->>B: Files and clipboard, directly and encrypted
```

## The hub

The hub is a small server that introduces devices to each other. It passes the connection messages along and serves the web app. File and clipboard content does not go through it.

There are two versions with the same rules:

| | On a laptop | On the web |
|---|---|---|
| Runs in | The laptop app or a single program | Vercel |
| Reaches | Devices on the same network | Devices on different networks too |
| Internet | Not needed | Needed |

The web version closes its connection to the hub every five minutes at most. The web app reconnects without stopping a running transfer. The phone and laptop apps do not do this yet, so a transfer there can fail.

## The direct connection

Devices connect with a WebRTC data channel, which is always encrypted. A device that joins offers a connection to everyone already in the room. If a connection fails, the same device tries again.

## A transfer

1. The sender offers a list of files with name, size and type.
2. The receiver accepts it, automatically by default, or rejects it.
3. Files are sent one after another in pieces of at most 32 KiB.
4. The receiver confirms what it has saved. The sender pauses when 4 MiB is unconfirmed, so a slow device is not flooded.
5. The receiver reports when every file is saved. Either side can cancel.

## One protocol, three platforms

The web app, the Flutter app and the Rust app each implement the protocol. The same test values are checked on all three. The pattern follows LocalSend, but the two are not compatible.
