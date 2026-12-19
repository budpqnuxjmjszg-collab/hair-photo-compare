# Hair Photo Compare

Free tool for providers. Take the same hair photos each visit, then show the patient
"this is you last time, this is you now". Photos stay on the device.

## Run it
- Laptop: double-click `Start_Windows.bat` (needs Python). The app opens at http://localhost:8080/
- Phone: the camera only works on https. Put the `dist` folder on any free https host
  (GitHub Pages, Netlify, Cloudflare Pages). Open the link on the phone, then
  "Add to Home Screen". The page holds no patient data. Photos stay on the phone.

## Rebuild after you change `src/template.html`
    node build.mjs

## Features
- Patients, visits, 8 photo spots (same list as HairPhotoTool: front, left, right, back, top, 3 trichoscopy)
- Add photos: pick many at once. The app reads each photo's date, makes one visit per day, and fills the spots in shooting order. Tap two photos to swap.
- Smart sorting: a small AI helper runs ON the device and puts each photo in the right spot. Photos are never uploaded. First use downloads the helper once (about 90 MB, from Hugging Face and jsDelivr). It works offline after that. Close-ups are sorted reliably. Head views use shooting order and the patient's last visit. Always check the review screen.
- Camera with a guide outline and a faint copy of the last visit to line up
- Compare: side by side, slider, fade, full-screen "Show patient", print
- PowerPoint export (same look as HairPhotoTool deck: title slide, timeline, one slide per spot)
- Consent form with signature, PIN lock, backup file
- Optional Dropbox auto-sync. Files are encrypted on the device (AES-256-GCM) before upload.

## Dropbox setup (once, 5 minutes)
1. dropbox.com/developers/apps -> Create app -> Scoped access -> App folder.
2. Permissions: tick files.content.write and files.content.read. Submit.
3. Settings: add Redirect URI = the exact address you open the app at (for example https://you.github.io/hair/ or http://localhost:8080/).
4. App ► Settings ► Dropbox auto-sync: paste the App key, choose a passphrase (8+ characters), Connect.
5. On the laptop: same app key, same passphrase.
Lose the passphrase = the Dropbox copy cannot be read. Nobody can recover it.

## HIPAA notes (not legal advice)
- With no Dropbox, nothing leaves the device. The clinic owns the device security:
  screen lock, disk encryption (BitLocker / FileVault / phone passcode), PIN in the app.
- With Dropbox, a copy of patient data is in the clinic's Dropbox. Get a BAA from Dropbox for your plan first.
- The app makes no diagnosis. Keep it that way (FDA).
- Have a lawyer check the consent wording.
