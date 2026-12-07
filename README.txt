STUDY BUDDY (installable version)

Files: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png
Keep all 5 files together in the same folder.

HOST IT (free, needs https):
 Option A - Netlify Drop: go to app.netlify.com/drop and drag the unzipped folder in.
 Option B - GitHub Pages: make a repo, upload the 5 files, then Settings > Pages > deploy from main branch.
 (Your cousin should own the account since you are under 18.)

INSTALL IT:
 Android / Chrome: open your link, tap "Install app" in the More panel (or the browser menu > Install app).
 iPhone / Safari: open your link, tap Share > Add to Home Screen.

NOTES:
 - It works offline after the first visit.
 - The AI helper and quizzes only work inside Claude. To use them on your own site you need a backend and an AI API key. Never put an API key in index.html.
 - Notifications only fire while the app is open.
 - If you update index.html later, change 'study-buddy-v1' in sw.js to 'study-buddy-v2' so phones fetch the new version.
