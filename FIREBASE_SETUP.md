# Jurassic Math on GitHub Pages + Word Quest Firebase

The full Jurassic Math Wild Discovery Edition is served by `index.html` and 24 static text assets because the embedded illustration and audio are large. Do not delete or rename any files under `assets/`.

## GitHub Pages
Go to **Settings → Pages → Build and deployment → Deploy from a branch**. Choose **main** and **/ (root)**, then save. The intended URL is:
https://michaellehr.github.io/jurassic-math/

## Shared Word Quest sign-in
The game uses the existing Firebase project `word-quest-173c9`, Firebase Auth email/password provider and verified user email. Its configuration matches the deployed `word-quest/account.js`. Same Word Quest credentials; progress remains separate.

Word Quest uses `users/{uid}`; Jurassic Math uses `jurassicSaves/{uid}`. Jurassic Math does **not** write into Word Quest's save document.

## Required Firestore rule
In the Firebase console, open **Build → Firestore Database → Rules**. **Preserve all existing Word Quest rules.** Add this match block INSIDE the existing `match /databases/{database}/documents {` block, alongside the other matches:

```javascript
match /jurassicSaves/{userId} {
  allow read, write: if request.auth != null
    && request.auth.uid == userId
    && request.auth.token.email_verified == true;
}
```

Click **Publish**. Do not replace the entire rules file with only this block.

In **Firebase Authentication → Settings → Authorized domains**, add `michaellehr.github.io` if not present. Email/password Authentication and Firestore must remain enabled.

## Migration and privacy
Before changing domains, open your old Jurassic Math version and export **Backup progress**. Browser localStorage cannot automatically transfer between Netlify and GitHub Pages. Upload/restore the backup in the new game, then choose **Import this device progress** when logging in with Word Quest credentials.

A new user with no Jurassic cloud save can import device progress or start clean. Existing cloud progress is not silently overwritten. If two devices change progress simultaneously, the app stops automatic cloud writes until the user resolves the conflict.

Cloud saves are compressed, versioned, and restricted to the authenticated user's UID. No Firebase private key or service-account secret is included. Firebase web config (API key) is a public identifier, not an admin credential.

## Limitations
The game currently has one Jurassic Math progress profile per Word Quest login; Word Quest's own progress is unaffected. Cloud saves require an internet connection and the Firestore rule above. When cloud sync is offline, local saves and pending changes are retained on the device, and incompatible concurrent edits require manual resolution. The new GitHub loader needs its static files to load before offline play; it is not a guaranteed offline-reload PWA. Browser and real Firebase login testing is still recommended after deploying.
