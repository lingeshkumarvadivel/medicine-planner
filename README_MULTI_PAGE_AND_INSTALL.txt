MY MEDICINE PLANNER — MULTI-PAGE PWA + ANDROID STUDIO PROJECT

GITHUB PAGES WEBSITE
1. Extract this ZIP.
2. Open the GitHub_PWA folder and upload its CONTENTS (index.html, manifest.webmanifest, sw.js, icon files) to the ROOT of your repository.
3. GitHub repository Settings → Pages → Deploy from a branch → main → /(root) → Save.
4. Open https://lingeshkumarvadivel.github.io/medicine-planner/ in Android Chrome.
5. Chrome menu → Install app (or Add to Home screen). This installs the PWA; it is not a separately distributed APK.

SEPARATE ANDROID APK
The Android_Studio_Project folder is an Android Studio project wrapper. Open that folder in Android Studio, allow Gradle sync, then Build → Build Bundle(s) / APK(s) → Build APK(s). The resulting APK is produced by Android Studio; it is not prebuilt in this ZIP.

PAGES INCLUDED
Reminders, Medicines table, Today's checklist, Inventory, History & adherence, Backup & restore. The data and existing features are preserved; pages use a shared local browser store on the device.

IMPORTANT
- Upload only GitHub_PWA contents to the GitHub Pages repository root, not the Android_Studio_Project folder.
- Do not upload prescription scans or JSON backups to a public repository.
- Verify medicine names, strengths, doses, schedules and food instructions with the prescribing clinician/pharmacist. The starting list is an unverified transcription.
- PWA install is not the same as APK installation. APK must be built in Android Studio using the included project.
