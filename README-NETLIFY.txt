ABOUT ME — Netlify version
==========================

Guest Notes + the Letter Wall are stored with Netlify Functions + Netlify Blobs (free).
Visitors do NOT need a Claude account.

IMPORTANT: "Dropped files" (drag & drop of a plain folder) is not reliable for Functions.
Use ONE of these:

A) GitHub (easiest from a phone/computer)
   1. Create a new GitHub repository and upload everything in this folder
      (keep the folder structure: netlify/functions/notes.mjs, package.json, netlify.toml, index.html, js/, css/, assets/).
   2. Netlify -> Add new site -> Import an existing project -> pick the repository.
      Build command: leave empty.  Publish directory: .   (the netlify.toml already says so)
   3. Deploy. Netlify installs @netlify/blobs from package.json by itself.

B) Netlify CLI (computer)
   npm install
   npm i -g netlify-cli
   netlify deploy --prod

After deploy: open the site -> Guest Notes -> send a note. The wall shows everyone's notes.

Notes
- Limits (server side): 30 s between notes, 5 per hour per visitor, max 500 characters.
- To read / delete notes: Netlify dashboard -> your site -> Blobs -> "guest-notes".
- The owner inbox (Claude-only feature) is not part of the Netlify version.
- The About Me page is encrypted; the codes are unchanged.
