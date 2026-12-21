# Soundboard

A free soundboard for iPhone. No App Store, no subscription. Big coloured pads, your own sounds, works offline, and the iPhone Action button can fire it.

## 1. Put it online (once, about 5 minutes, free)

GitHub Pages hosts it for free at a link like `https://YOURNAME.github.io/soundboard/`.

1. On a computer, sign in or sign up at github.com (free).
2. Click **+ › New repository**. Name it `soundboard`, leave it **Public**, click **Create repository**.
3. Click **uploading an existing file**, drag in every file from this folder (`index.html`, `sw.js`, `manifest.webmanifest`, the three `.png` icons), then **Commit changes**.
4. Go to **Settings › Pages**. Under *Branch*, pick `main` and `/ (root)`, click **Save**.
5. After a minute the page shows your link. Send it to your friends.

## 2. Install on each iPhone

1. Open the link in **Safari**.
2. Tap **Share** (square with arrow) › **Add to Home Screen**, keep **Open as Web App** on, tap **Add**.
3. Open it from the Home Screen once while online. After that it works with no signal.

Edit mode (top right) lets you rename, recolour, add a sound from Files or Voice Memos, or record one. Everything is saved on that phone only.

To give friends your board: **⋯ › Share this board with friends** sends one file (AirDrop or Messages). They open the app and use **⋯ › Load a board a friend sent**.

## 3. Action button (iPhone 15 Pro and later)

iPhones block web pages from making sound until you touch the screen, so there are two ways to set it up.

**A. Instant sound (recommended).** Press the button, the sound plays. No app opens, works offline.

1. In the app tap **Edit**, tap the pad, tap **Save file for Action button**, **Save to Files**, and choose **iCloud Drive › Shortcuts**.
2. Open the **Shortcuts** app, tap **+**.
3. Add **Get File**. Turn off **Show Document Picker** and type the file name, e.g. `air-horn.wav`.
4. Add **Play Sound**. Name the shortcut, e.g. "Air horn".
5. **Settings › Action Button**, swipe to **Shortcut**, pick it.

Want a choice of sounds? Start the shortcut with **Choose from Menu**, one option per sound, each with its own Get File + Play Sound.

**B. Open the board on a sound.** Press the button, the board opens with that sound ready, tap once to hear it.

1. In the app: **⋯ › Set up the Action button** and copy a link, e.g. `…/soundboard/?play=air-horn` (or `?play=random`).
2. Shortcuts › **+** › **Open URLs**, paste the link.
3. **Settings › Action Button › Shortcut**, pick it.

Notes: iOS opens these links in Safari, not the Home Screen app, and Safari keeps its own copy of your sounds. The starter sounds always work; for your own sounds, add them in Safari too (or use option A). Just want the board open? Use **Open URLs** with the plain link.

## Files

- `index.html` – the whole app
- `sw.js` – offline support (change `VERSION` when you update files)
- `manifest.webmanifest`, `*.png` – Home Screen name and icon
