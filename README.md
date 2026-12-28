# Smart Calculator

A Hebrew, right-to-left calculator prototype.

## What's included

- Calculator with keyboard support and per-browser calculation history.
- Demo sign-up and sign-in flow.
- Optional location sharing started by the signed-in user; the browser's location permission prompt is respected.
- Camera preview and microphone level meter, each started only by an explicit user action.
- Clear stop controls. Camera and microphone streams are local previews/meters only: they are not recorded, uploaded, or streamed to an administrator.

## Important prototype limitations

This is a front-end demo, not a production user-management system.

- Demo accounts and history are stored in this browser's local storage. They are not secure authentication and are not shared across devices.
- Location coordinates remain in the current browser session and are not sent to a manager or server.
- Camera and microphone data never leave the device in this prototype.
- Browser and operating-system permissions remain in force. A prior permission grant does not authorize covert or continuous capture.

Before public launch, connect a secure backend (for example Supabase Auth + database), implement server-side role checks, and add a clear, revocable consent flow. Any location sharing to an administrator should be explicit, visible, purpose-limited, and stoppable by the user. Camera/microphone sharing should require a visible active session and a clear stop control.

## Run locally

Open index.html in a browser. Camera and microphone access generally require HTTPS or localhost. GitHub Pages can host the static front end after enabling Pages in repository settings.

## Deploy with GitHub Pages

1. Open the repository Settings.
2. Choose Pages.
3. Under Build and deployment, select Deploy from a branch.
4. Select main and /(root), then Save.
5. Wait for the Pages deployment link to appear in Settings → Pages.

Do not use real passwords in this demo.
