# Spark Data Quest: install as an app

Spark Data Quest is an Asili Research and Advisory learning game. This folder is the installable version: once it is online, your phone can add it to the home screen, and it opens full-screen like any other app and works offline.

## What is in the folder

| File | What it does |
|---|---|
| index.html | The game, workbook, data files and SQL and Python labs |
| manifest.webmanifest | Tells the phone the app's name, icon and colours |
| sw.js | Saves the app on the phone so it works offline |
| sql-wasm.js and sql-wasm.wasm | The SQL engine for the SQL lab |
| icons/ | The app icons |

## Put it online with GitHub Pages (free, about 10 minutes)

1. Sign in at https://github.com (create a free account if you do not have one).
2. Create a new repository called `spark-data-quest`, set to Public. GitHub Pages is free for public repositories.
3. On the repository page, choose Add file, then Upload files. Unzip this folder and drag in everything inside it, including the icons folder. Press Commit changes.
4. Go to Settings, then Pages. Under Build and deployment, set Source to Deploy from a branch, choose the main branch and the / (root) folder, and press Save.
5. Wait a minute or two. Your app's address will be `https://YOUR-USERNAME.github.io/spark-data-quest/`.

## Install it on your phone

- Android (Chrome): open the address, tap the three-dot menu, then Add to Home screen or Install app.
- iPhone (Safari): open the address, tap Share, then Add to Home Screen.

Open it once while online so it can save itself for offline use.

## Moving your progress

Progress is saved separately on each website, so the app starts empty. To carry your progress over from the Claude version, open Data and settings in the old version, press Back up or restore and copy the code. Then do the same in the app and press Restore from this code.

## What works offline

Everything except the Python lab, which downloads Python (about 30 MB) the first time and needs a connection. The workbook's course links also need a connection.

## Updating the app

When a new version of index.html is ready, upload it to the same repository in the same way. The app picks up the change the next time it opens online. If it does not, open sw.js, change `spark-quest-v1` to `spark-quest-v2`, and upload that too.
