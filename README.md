# JKW Truck Load Tracker – installable app wrapper

## 1. Update the Apps Script (2 min)
- Open the script behind the "JKW Truck Loads" sheet (Extensions > Apps Script).
- Add `.setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL)` to `doGet` (see APPS-SCRIPT-CHANGE.gs).
- Deploy > Manage deployments > edit > Version: New version > Deploy.
- Check **Who has access** is set to **Anyone**. With "Anyone with a Google account", sign-in won't work inside the app.
- Copy the web app URL (ends in `/exec`).

## 2. Paste the URL
- Open `index.html` and replace `PASTE_YOUR_DEPLOYMENT_ID_HERE...` in `TRACKER_URL` with your full `/exec` URL.

## 3. Host it free on GitHub Pages (5 min)
1. Sign up at github.com (free).
2. New repository, name it e.g. `jkw-loads`, set to Public, create.
3. "uploading an existing file" > drag in all files from this folder > Commit.
4. Settings > Pages > Source: "Deploy from a branch" > Branch: `main` / root > Save.
5. After about a minute your app is at `https://YOUR-USERNAME.github.io/jkw-loads/`

## 4. Install on the phone
1. Delete the old badged shortcut.
2. Open the GitHub Pages link in Chrome.
3. Menu (⋮) > **Install app** (not "Add to home screen" – if you only see that, wait a few seconds and reload).
4. The JKW icon lands on the home screen and in the app drawer with no Chrome badge, and opens full screen.

Send operators the same link: one tap to install on Android. On iPhone/iPad: open it in Safari > Share > Add to Home Screen.
