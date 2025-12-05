
# Pulimuttayi — Full Project (Node + Express backend)

This project turns your frontend into a real admin-backed site that saves data to the server.

## What's included
- index.html (your uploaded copy)
- app.js (your uploaded copy)
- style.css (your uploaded copy)
- data.js.orig (your original data.js uploaded)
- data.js (updated client-side manager that talks to server)
- server.js (Node + Express server)
- package.json
- db.json (initial data)
- uploads/ (empty folder for uploads)

## Quick start (local)
1. Install Node.js (https://nodejs.org)
2. Open terminal in project folder.
3. Install dependencies:
   ```
   npm install
   ```
4. Start server:
   ```
   npm run dev
   ```
   or
   ```
   node server.js
   ```
5. Open the site:
   - If you serve statically from server: http://localhost:4000/index.html
   - Or open index.html directly (client will try API at http://localhost:4000 if running on localhost)

## Default admin credentials (demo)
- username: achu
- password: achu

(These are set in server.js via ADMIN_USER / ADMIN_PASS env vars. Change before deploying.)

## Notes & next steps
- The project keeps your original files as backups: `data.js.orig`.
- Replace any client-side references to DataManager.fileToBase64(...) with `await DataManager.uploadFile(file)` to use server upload.
- The server stores data in `db.json` and uploaded images in `/uploads`.
- This is a demo-level auth implementation. For production, add bcrypt, sessions/JWT, HTTPS, and input validation.

If you want, I can:
- Patch your `app.js` automatically to call the server for login & uploads.
- Produce a zip with the patched `app.js` replacing the old one.
- Provide a PHP version for cPanel hosting.

Enjoy! 🎉
