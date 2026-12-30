# Liquid Drop for Telegram Web A

Carry photos and files between chats and Mini Apps without saving them first.

- **Drag from a message.** Hold a photo or file and move your finger (or drag with the mouse). Drop it on the message field, into the pocket, or into an open Mini App.
- **Pocket.** Holds up to 5 items and stays with you when you switch chats. Tap it, or hold the empty message field, to insert everything.
- **Split view for Mini Apps (phones).** The app opens under the live chat, so both stay usable. Drag a photo down, edit it, drag the result back up.

[![Mini App open under the chat](preview.png)](demo.mp4)

[Watch the 21-second video](demo.mp4)

## Try it

Base: [Ajaxy/telegram-tt](https://github.com/Ajaxy/telegram-tt) 13.0.9, commit `5ccf8da8192c3013ef64609d4624dc94b33a3c6a`. Node 24.

```sh
# Run this next to liquid-drop.patch
git clone https://github.com/Ajaxy/telegram-tt && cd telegram-tt
git checkout 5ccf8da8192c3013ef64609d4624dc94b33a3c6a
git apply ../liquid-drop.patch
# The offline demo never uses these values, but the build needs them
printf 'NODE_ENV=development\nTELEGRAM_API_ID=1\nTELEGRAM_API_HASH=demo\nBASE_URL=https://web.telegram.org/a/\n' > .env
npm ci
```

Offline demo with invented chats, no account needed. Run each command in its own terminal, then open http://localhost:1235:

```sh
APP_ENV=development npx vite --config demo/vite.config.ts --mode development --port 1235
npx vite --config demo/studio/vite.config.ts
```

Use a phone-sized window with touch emulation to see the split view. Quick Studio is in the attachment menu.

## Code

| Path | What it does |
| --- | --- |
| `src/util/mediaDrag.ts` | One drag for the whole app: spring preview and a list of drop targets |
| `src/components/middle/message/hooks/useMessageMediaDrag.ts` | Starts the drag from a message, touch and mouse |
| `src/components/middle/MessagePocket.tsx`, `src/global/actions/ui/messagePocket.ts` | The pocket |
| `src/components/modals/browser/` | Split view (`split` modal state) |
| `src/components/modals/browser/hooks/useWebAppFileTransfer.ts` | File exchange with Mini Apps |
| `demo/` | Offline demo and a sample Mini App, not part of the feature |

## Proposed Mini App events

These do not exist in Telegram today. They are sent as structured messages, because files do not fit into JSON.

- From the app: `web_app_setup_file_transfer`, `web_app_attach_files`, `web_app_file_drag_start`, `web_app_file_drag_move`, `web_app_file_drag_end`, `web_app_file_drag_cancel`
- To the app: `files_received`, `files_failed`, `file_drag_offered`

An app must declare support first. It gets only the files the user drops on it, and they go only to the origin it was opened with. An app cannot send anything itself: the usual Telegram attachment window always opens. Up to 10 files at a time. Protected and self-destructing messages are excluded.

The patch also makes a Mini App that loads instantly from cache no longer miss its first events (`useWebAppFrame.ts`).

## Tested

Touch and mouse scenarios in Chromium on the demo data, and an earlier build by hand on an iPhone. Not tested: a real account, Android, large files, albums, the keyboard in split view.

Dragging a photo out of the chat to the desktop is replaced by this gesture.

License: GPL-3.0-or-later, same as Telegram Web A. Made with AI tools. Demo photos are CC0.
