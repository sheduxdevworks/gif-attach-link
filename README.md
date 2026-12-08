# GifAttachLink

A Vencord userplugin. When you send a GIF, it uploads the GIF as a real attachment and keeps the link in the same message.

Works with Klipy, Tenor, Giphy and Discord's own `.gif` links. It handles the GIF picker and links you type or paste.

## Features

- GIF is sent as an attachment and the link stays in the message
- Pick the servers it runs in from the plugin settings, with search and server icons
- Optionally pick channels inside a server. No channel picked means every channel
- Optional DM and group chat support
- Klipy pages sit behind Cloudflare, so the plugin opens them in a hidden window to find the real GIF

## Install

You need a Vencord build from source. See the [Vencord docs](https://docs.vencord.dev/installing/custom-plugins/).

```sh
cd Vencord/src/userplugins
git clone https://github.com/sheduxdevworks/gif-attach-link gifAttachLink
cd ../..
pnpm build
pnpm inject
```

Restart Discord fully (Ctrl+R is not enough because the download code runs in the main process). Then enable GifAttachLink in Settings, Plugins, and pick your servers.

## Notes

- GIFs are limited to 25 MB
- The first Klipy GIF can take a few seconds to send
- Desktop client only, because of `native.ts`

## License

GPL-3.0-or-later, same as Vencord.
