MY GRID - APK BANANE KE STEPS (free, Android Studio ki zarurat nahi)

1. github.com par free account banaiye (ya login kijiye).
2. Naya repository banaiye (+ > New repository). Naam kuch bhi rakhiye, "Public" chuniye, Create dabaiye.
3. Is zip ko khol kar uski saari files/folders repository mein upload kijiye:
   "uploading an existing file" ya Add file > Upload files.
   Computer ke browser se folders (www aur .github) drag karke daal sakte hain.
   Phone se ho toh: www/index.html, package.json, capacitor.config.json, .gitignore upload kijiye,
   phir Add file > Create new file mein naam likhiye  .github/workflows/build-apk.yml
   aur build-apk.yml ka text paste kijiye.
4. Commit changes dabaiye.
5. Upar "Actions" tab kholiye. "Build APK" chalta dikhega (5-10 minute lagte hain).
6. Hara tick aane par us run par tap kijiye. Neeche "Artifacts" mein "my-grid-apk" download kijiye.
7. Zip kholne par app-debug.apk milegi. Use phone mein kholiye aur install kijiye
   (Android "unknown sources" ki permission maangega, allow kijiye).

App ka naam badalna ho toh capacitor.config.json mein appName badaliye.
App ka design/features badalne ho toh www/index.html badaliye aur dobara upload kijiye.
