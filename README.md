# Photo Drop

Send photos from your phone to any computer by scanning a QR code. Nothing to install.

## How to use

1. Open the Photo Drop website on the computer. A QR code appears.
2. Scan it with your phone camera.
3. Tap **Choose photos** and pick from your library.
4. The photos appear on the computer. Click **Save** on one, or **Save all (.zip)**.

The phone doesn't need to be on the same Wi-Fi; mobile data works too.

## Privacy

Photos go straight from the phone to the computer's browser tab over an encrypted
WebRTC connection. They are not uploaded to or stored on any server, and they're gone
when the tab closes, so save the ones you want first.

The free public [PeerJS](https://peerjs.com/) service is used only to introduce the
phone and computer to each other (and, if a direct link isn't possible, to relay the
already-encrypted data).

## What's inside

`index.html` is the whole app: a single self-contained page with its libraries built in
(PeerJS 1.5.4, JSZip 3.10.1 and qrcode-generator 1.4.4, all MIT-licensed).
