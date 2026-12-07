# Windows 7 Ultimate Edition Simulator

A browser-based desktop simulator inspired by Windows 7 Ultimate Edition. It recreates the desktop, taskbar, Start menu, and a collection of familiar applications in a single HTML page. This is a simulator, not a Windows operating system.

The interface includes a refreshed blue desktop, Aero-inspired glass surfaces, taskbar, and application icons. Original simulator features are retained. The project is distributed under the Apache License 2.0; see [LICENSE](LICENSE).

## Features

- Windows 7-inspired desktop, Start menu, taskbar, and live clock
- Draggable application windows with minimize, maximize, and close controls
- Computer Explorer with simulated folders and drives, folder search, and Back, Forward, Up, and address navigation
- Simulated file and folder actions: create, edit, rename, copy, cut, paste, delete, restore, and permanently delete
- Recycle Bin, simulated Local Disk (C:), DVD drive, and disk capacity
- Notepad, Paint, Calculator, Windows Media Player-style interface, and Internet Explorer-style browser
- Control Panel, personalization, network and system settings
- Mobile-friendly layout and simulated shutdown

## Run locally

This is a static site and does not require a package install or build step. With Python 3 installed, run:

```sh
./run.sh
```

Then open <http://127.0.0.1:8000> in a browser. Alternatively, serve the project directory with any local static file server and open `index.html`.

## Use on Android

Open the hosted simulator in a mobile browser, or download `index.html` and open it with a browser that supports local HTML files. For the most reliable experience, serve the file over HTTP. Tap the Windows Start button to open the Start menu; tap or double-tap desktop icons to launch applications. In Computer Explorer, select an item and choose Open, or double-tap it.

## Storage and safety

Explorer content and supported app settings are simulated and saved in the browser's local storage when available. They are not written to your device's real file system, and the simulated drives do not represent actual storage capacity. Clearing browser site data may remove saved simulator changes.
