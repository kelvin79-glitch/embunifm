EMBUNI FM PWA STARTER FILES

Upload these four files to the ROOT of the same GitHub repository/folder where your current index.html lives:
- index.html (replace the existing index.html with this updated copy)
- manifest.json
- service-worker.js
- icon-192.png
- icon-512.png

Then let Netlify deploy. Open the live website in Chrome on Android, refresh it, and check the browser menu for Install app / Add to Home screen.

IMPORTANT:
- Keep a backup of your existing index.html before replacing it.
- The live radio stream still needs internet. The service worker only caches the website shell and icons; it does not download or cache the live broadcast.
- Notifications, listener messages, polls, and a news publishing system are not included in this first PWA foundation. They need separate setup.
- The existing Caster.fm player embed and Google Search Console verification meta tag have been preserved.
