TAP AND SPEAK: INSTALLABLE PHONE APP

Files in this folder (keep them together):
  index.html, sw.js, manifest.webmanifest, and the four icon .png files.

STEP 1: PUT IT ONLINE (free, a couple of minutes)
Installable apps must be served over https, so the folder needs a web address.
Pick one:
  - Netlify Drop: open app.netlify.com/drop and drag this whole folder onto the page.
    You get a link right away.
  - GitHub Pages: upload these files to a repository, then turn on Pages in the
    repository Settings.
  - Cloudflare Pages: create a project and upload this folder.

STEP 2: INSTALL IT
  Android (Chrome): open your link, then tap "Install app" on the page, or use the
    browser menu and choose Install app.
  iPhone or iPad (Safari): open your link, tap the Share button, then Add to Home Screen.
  Computer (Chrome or Edge): click the install icon at the right end of the address bar.

KEEPING YOUR CARDS IN GIT
  The app keeps cards inside the phone's browser, not in your repository, so git cannot
  see them. To put them in git:
  1. Open the app and go to the Backup tab.
  2. Tap Download cards.json (keep that exact name).
  3. Copy cards.json into your repository, next to index.html, then commit and push.
  A new install then starts with those cards. On a phone that already has the app, open
  the Backup tab and tap "Load cards.json from the app" to add any new cards.
  To move cards to another device, use "Restore from a file" on the Backup tab.

VOICE RECORDINGS
  In the Add card tab (or the pencil button on a card) tap Record, say the word, then tap
  Stop. Recordings are up to 10 seconds. A card with a recording plays your voice instead
  of the computer voice. The browser asks for microphone permission the first time.
  Recordings are saved inside cards.json too, so Backup keeps them.

AUTOMATIC SPEED
  "Automatic speed" is on by default. The app reads each word clearly at about 0.8x speed and
  speeds up long phrases so they finish before the next repeat. It also learns how long a
  word takes on your phone's voice. Untick it to use the Speed slider yourself.
  Each card also has its own Speed setting (Add card tab, or the pencil button). Leave it on
  Automatic, or choose a level for that card only.

GOOD TO KNOW
  - After the first open, the app works with no internet connection.
  - Opening index.html straight from your files still works as a normal page, but it
    cannot be installed that way.
  - Cards are saved on the device, in the browser the app was installed from. They do
    not sync to your other devices, and clearing the browser's site data deletes them.
  - Words are read with the voices built into the phone. If a language sounds wrong or
    stays silent, add that language's voice in the phone's text-to-speech settings.
  - To update the app later, upload the new files over the old ones.

UPDATING THE APP
  Upload the new files to your repository, wait a few minutes, then open the app, go to
  Settings and tap Check for updates. If a new version is found, tap Update now. Your cards stay
  on the phone. A red dot on the Settings tab means an update was found.
