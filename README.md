# Mobile InputFile circuit disconnect repro

Minimal Blazor Server (.NET 10) project to reproduce the issue where **InputFile's `OnChange` event does not fire** when the native file picker is left open on Chrome mobile long enough for the SignalR circuit to disconnect.

## The issue

On Chrome (especially mobile), when the user opens the native file picker:

1. The page is backgrounded/suspended.
2. Chrome may close the WebSocket (SignalR) after a few seconds.
3. When the user selects a file and returns, the file input's `change` event fires in the browser, but the Blazor Server circuit is disconnected, so the .NET `OnChange` handler is never invoked.
4. After reconnection, the event is not replayed—the selected file is effectively lost.

## How to run

```bash
cd C:\Repos\MobileInputFile
dotnet run
```

Open the app in the browser (e.g. https://localhost:5xxx or the URL shown in the console).

## How to reproduce

1. Use **Chrome on a real mobile device**, or Chrome on desktop with **DevTools → device toolbar** (mobile emulation).
2. Go to the home page (file upload area).
3. Tap **Browse** so the native file picker opens.
4. **Leave the picker open for 5–10 seconds** (do not select a file immediately).
5. Then select a file and confirm.

**Expected:** The selected file name and size appear, and "InputFile OnChange last fired" shows a timestamp.

**Actual (when the bug occurs):** Nothing updates. The circuit disconnected while the picker was open, so `OnChange` never ran. The reconnection modal may have appeared briefly when returning to the page.

## Project contents

- **Blazor Server** with InteractiveServer render mode.
- Single page: **InputFile** with a label "Browse" and display of the selected file and last `OnChange` time.
- **.NET 10** (net10.0).

No auth, no database—only the minimal setup needed to demonstrate the InputFile behavior.

## Reported for

This repo is intended to be shared with Microsoft (e.g. GitHub issue) so they can reproduce the InputFile/SignalR disconnect scenario on Chrome mobile.
