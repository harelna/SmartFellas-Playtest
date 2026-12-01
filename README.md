# Smart Fellas playtest builds

Gator mobsters, fart guns, fast movement. This repo only holds **playtest builds**; the source code is private.

## Install (once)
1. Download **[SmartFellas.zip](https://github.com/harelna/SmartFellas-Playtest/releases/latest/download/SmartFellas.zip)**.
2. Unzip it anywhere you can write to (Desktop or Documents, not Program Files).
3. Run `SmartFellas.exe`. If Windows SmartScreen warns you, click **More info → Run anyway**.

## Updates
When a new build is out, the main menu says **"New version ready"**. Press **Update and restart**. Only the changed files are downloaded.

## Playing together
- **Host:** press **Host**. You get a 6-letter **join code** (it's shown on screen and copied to your clipboard). Paste it to your friends.
- **Join:** type the code in **Join a friend** and press **Join**. No Tailscale or port forwarding needed.
- Everyone needs the same build: if a join says "different game version", restart and update.

## Black screen?
Run the game with `-force-d3d11` (make a shortcut to `SmartFellas.exe` and add it at the end of "Target").
