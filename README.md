# Garage Lift

Offline workout tracker for iPhone. All workout data is stored on the phone; nothing is sent to a server.

## Files (upload all of them together)
- `index.html`: the app
- `sw.js`: lets the app work offline
- `manifest.webmanifest`, `icon-180.png`, `icon-512.png`: Home Screen app name and icon

(`prompt.txt` and this README don't need to be uploaded.)

## Put it on your iPhone

### Option A: Netlify Drop (quickest, about 2 minutes)
1. On your PC, go to https://app.netlify.com/drop
2. Drag this whole folder onto the page.
3. Create a free account when asked, so the site stays up permanently.
4. Open the `https://….netlify.app` link on your iPhone in **Safari**.
5. Tap **Share → Add to Home Screen**.

### Option B: GitHub Pages
1. Create a new GitHub repository and upload the files.
2. Go to **Settings → Pages → Deploy from branch → main / root**.
3. Open `https://<username>.github.io/<repo>/` in Safari, then **Share → Add to Home Screen**.

## Important
- **Always launch from the Home Screen icon.** Data saved there is kept separately from regular Safari tabs. Safari may also clear data for websites you haven't visited in 7 days; Home Screen apps don't have that limit.
- **Back up every couple of weeks:** Settings → Export backup → Save to Files (iCloud Drive).
- **Updating the app:** change the files, set `VERSION` in `sw.js` to a new value (e.g. `garage-lift-v2`), and upload again. Open the app twice to get the new version. Your data isn't affected.
