# How to use Locally

[Back to the README](../README.md)

## Rooms

A room connects your devices. It has a 12-character code, shown as text and as a QR code.

- **Open a room:** choose **Buka ruang** on the [website](https://locally-private.vercel.app).
- **Join from a phone:** scan the QR code.
- **Join from another computer:** click the code to copy the room link and open it there, or type the code in the settings under **Pindah ke ruang lain**.
- **Leave a leaked room:** choose **Buat ruang baru** in the settings.

## Send files

- Drop files anywhere in the window to send them to every device.
- Drop them on a device name to send to that device only.
- Click a device name to choose files or write text.

Files are received and saved right away. To approve each one first, turn off **Terima file otomatis** in the settings. Existing files are never overwritten.

## Clipboard

| Device | When a copy is sent |
|---|---|
| Laptop app | Right away |
| Phone app and browser | When you open Locally again, because the system does not allow reading the clipboard in the background |
| Safari and Firefox | When you press Ctrl+V or Cmd+V in Locally |

Turn off **Sinkron clipboard** in the settings to stop this. Text and PNG images up to 32 MiB are supported.

## From the terminal

```bash
locally code
locally receive --yes --dir ~/Downloads --code AB12-CD34-EF56
locally send --code AB12-CD34-EF56 photo.jpg video.mp4
locally clip --code AB12-CD34-EF56 "text for the clipboard"
```

The command line tool is not published yet.

## Limits

- Folders cannot be sent yet.
- An interrupted transfer starts again from the beginning.
- On phones, an image from another device's clipboard is saved as a file.
- iPhone asks for paste permission on every new copy. Choose **Allow** in Settings, Locally, Paste from Other Apps.
- iPhone drops the connection when the app stays in the background for long.
- On the web version, some office and mobile networks block direct connections, so devices may fail to connect.
- Locally cannot exchange files with the LocalSend app.
