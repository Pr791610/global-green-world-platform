GLOBAL GREEN & SAFE WORLD — GitHub + Netlify

DEPLOY: Upload the CONTENTS of this folder to the ROOT of one GitHub repository. Keep index.html, netlify.toml, manifest.webmanifest, sw.js and the icons/ folder at the root/paths shown.

NETLIFY: Add new site → Import an existing project → choose the same GitHub repository. Build command: leave empty. Publish directory: . (dot). Save and deploy. Future commits to the connected branch trigger automatic deploys.

IMPORTANT: Do not upload only the HTML file if you want PWA install/offline support. Upload the complete folder.

PERSONAL DATA: Photos, profile, tasks, saved links and individual tile backgrounds are stored in the visitor's own browser/device. They are not automatically synced to GitHub/Netlify or to other phones. Back up/export personal material from inside the portal before clearing browser data.

MUSIC: Local audio files are stored on the current device. For music shared with every visitor, upload audio files to a /music/ folder and add their public relative URLs to SHARED_TRACKS in the music script. Browser autoplay restrictions mean sound starts only after the visitor taps Play.

HTTPS: Use the Netlify HTTPS URL for PWA installation and service-worker/offline support.


SUPER MUSIC PRO: За заедничка музика постави аудио датотеки во /music/ и додај ги во music-library.json. Плеерот поддржува директни аудио URL и официјални embed плеери за YouTube, Spotify, SoundCloud и Apple Music. Користи само музика со соодветни права.
