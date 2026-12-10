# Stretch Tracker

A small offline web app (PWA) for tracking a daily stretching routine on iPhone and iPad.

- **Today**: check off stretches, see progress, and use the built-in timer for timed holds. It counts down left and right sides automatically and checks the stretch off when it finishes. Use ‹ › to fill in past days.
- **History**: current and best streak, a 16-week calendar heatmap (tap a day to open it), and per-stretch counts.
- **Stretches**: add, edit, delete and reorder stretches. Each one is time- or rep-based, can be per side, and can have notes. You can also export and import a backup here.

Data is stored on each device (`localStorage`). To copy your data from iPhone to iPad, use **Export backup** on one and **Import backup** on the other.

## Publish to GitHub Pages (PowerShell)

1. Unzip this folder somewhere, e.g. `C:\Users\<you>\Projects\stretch-tracker`.
2. Create an empty repo named `stretch-tracker` at https://github.com/new. Don't add a README.
   (Or, if you use the GitHub CLI: `gh repo create stretch-tracker --public`)
3. In PowerShell:

```powershell
cd $HOME\Projects\stretch-tracker
git init
git add .
git commit -m "Stretch tracker PWA"
git branch -M main
git remote add origin https://github.com/dbebout/stretch-tracker.git
git push -u origin main
```

4. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.
5. After a minute or so, the app is live at **https://dbebout.github.io/stretch-tracker/**

## Install on iPhone / iPad

Open the link in **Safari** → tap **Share** → **Add to Home Screen**. It opens full screen and works offline.

## Updating the app later

Edit the files, then in `sw.js` bump `CACHE` (e.g. `stretch-tracker-v2`) and push:

```powershell
git add .
git commit -m "Update"
git push
```

Phones pick up the new version the next time you open the app, sometimes on the second launch.

## Notes

- Timer beeps follow the iPhone's silent switch. If it's on silent, you'll see the timer finish but won't hear it.
- The screen stays awake while a timer runs (iOS 16.4+).
