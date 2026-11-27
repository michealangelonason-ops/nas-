# Nas - Track and Improv: how to open it and make it an app

## 1. Quick look (no install)
Open index.html in Chrome or Safari. Everything works, but it can't be installed this way.

## 2. Make it a real app (recommended)
An installable app needs to be hosted on a free https link.
- Phone only: create a free GitHub account, make a new repository, use "Add file > Upload files" and upload everything in this folder (also the hidden .github folder if your phone shows it). Then Settings > Pages > Deploy from a branch > main > root. After about a minute you get a link.
- With a computer: drag this folder onto app.netlify.com/drop.
Then open the link on your phone:
- Android (Chrome): tap Install in the app header, or menu > Install app.
- iPhone (Safari): Share > Add to Home Screen.
It opens full screen with its own icon and works offline.

## 3. Get an APK (GitHub builds it for you, free)
1. Make a free GitHub account and a new repository.
2. Upload this whole folder to it. On a computer, drag the folder onto the Upload page; GitHub takes about 100 files at a time, so upload in batches (loose files, then audio, art, fonts). Keep the folder names.
3. The build script must be at .github/workflows/apk.yml. If your file picker hides dot-folders, use Add file > Create new file, type that path, and paste in the contents of apk-workflow.yml.
4. Open the Actions tab, pick "Build APK", and press Run workflow. Wait a few minutes.
5. Open the finished run, download the "nas-apk" artifact, unzip it, and install app-debug.apk on your phone (allow installs from unknown sources).
The APK holds the whole app, music included, so it works offline. To update it later, change the files and run the workflow again.

Other option: host the folder on HTTPS and paste the link into pwabuilder.com to package it as Android. That APK loads the site online and may show an address bar unless the site is verified.

## What's inside
- audio/: 10 music tracks (about 3 minutes each, one per theme) and 11 sound effects. The music is generated, not hand-composed.
- art/: a picture for every skin (46) and every case (10).
- fonts/: bundled fonts, one display font per theme plus the body font. They are open-source (SIL OFL); the license texts are in fonts/OFL.
- Opening index.html straight from your files uses fallback sounds and may skip the fonts and music. Host it (step 2) or use the APK for the full experience.

## Notes
- Your data is stored on the device. Use Skins > Export backup now and then.
- When you update index.html later, change the cache name in sw.js (nas-v1 to nas-v2).
