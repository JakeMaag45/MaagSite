# MaagPaste Web

The live dashboard for [MaagPaste](https://github.com/<your-username>/MaagPaste)
— sign in and watch your clipboard history sync in real time from any browser.

This is a single self-contained `index.html` — no build step, no dependencies
to install.

## Publish it (GitHub Pages)

```bash
git init
git add .
git commit -m "Initial commit: MaagPaste web dashboard"
git branch -M main
git remote add origin https://github.com/<your-username>/MaagPaste-Web.git
git push -u origin main
```

Then on GitHub: **Settings → Pages → Source → branch `main`, folder `/ (root)`**.
After a minute your site is live at:

```
https://<your-username>.github.io/MaagPaste-Web/
```

## One-time setup: Firebase security rules

This site and the MaagPaste desktop app share the same Firebase project.
Before using it for real, lock the database down so each account can only
read/write its own data. In the
[Firebase console](https://console.firebase.google.com/) → your project →
**Realtime Database → Rules**:

```json
{
  "rules": {
    "users": {
      "$uid": {
        ".read": "$uid === auth.uid",
        ".write": "$uid === auth.uid"
      }
    }
  }
}
```

Click **Publish**.

## What it does

- Sign up / sign in with the same account as the desktop app
- Live feed of everything copied on your PC, grouped by Today / Yesterday /
  This Week / This Month / This Year / Older
- Click any entry to copy it to your clipboard
- Logging out is always one click — no password needed
- Settings (and deleting history) are locked behind re-entering your password
