# VR Soundboard

A static, phone-friendly soundboard that also runs in Meta Quest Browser.

## Run it
1. Extract this ZIP.
2. Open `index.html` in a modern browser, or upload the files to a GitHub Pages repository.
3. On Android, open the hosted page in Chrome and use **Add to Home screen** if offered.
4. On Quest 2, open the same hosted page in Meta Quest Browser.
5. Tap **Enable audio** once, then tap a sound.

## Phone companion mode
Keep the phone speaker close to the Quest headset microphone. Set the VR game's microphone/voice-chat input normally. The game hears the sound acoustically through the microphone.

## Important platform limitation
A standalone Quest app or Quest Browser page cannot directly inject audio into another Quest game's microphone or run as a guaranteed overlay on top of an immersive game. The Quest browser version plays audio locally. The phone-speaker method is the practical standalone workaround.

## Files
- `index.html` - complete app
- `manifest.webmanifest` - installable web app metadata
- `sw.js` - basic offline app shell cache

Uploaded audio is loaded locally for the current page session; it is not uploaded to a server.
