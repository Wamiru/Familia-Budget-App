# Google sign-in setup (Android)

v34 calls the native `@capacitor-firebase/authentication` plugin through
`Capacitor.Plugins.FirebaseAuthentication`. The web code is done; these native
steps happen on the build machine because `android/` isn't committed.

1. **Firebase project** — in the [Firebase console](https://console.firebase.google.com) create a project, add an Android app with package `com.familiabudget.app`, and enable **Authentication → Sign-in method → Google**.
2. **SHA-1 fingerprints** — add the SHA-1 of your debug key and your upload key under Project settings → Your apps. After the first Play upload, also add the **App signing key** SHA-1 from Play Console → Setup → App signing (Play re-signs the app, and sign-in fails without it).
   `keytool -list -v -keystore <your.keystore> -alias <alias>`
3. **google-services.json** — download it to `android/app/google-services.json`. Don't commit it to the public repo.
4. **Gradle** — make sure the Google Services plugin is applied (Capacitor's template applies it automatically when `google-services.json` exists). In `android/variables.gradle`, inside `ext { }`, add:
   ```gradle
   rgcfaIncludeGoogle = true
   androidxCredentialsVersion = '1.3.0'
   ```
5. **Sync** — `npm install && npx cap sync android`, then Clean → Rebuild in Android Studio.
6. **Test on a real phone** — More → Linked Account → Link. Expected: Google account picker, then "Signed in as …". Then Manage → delete, and confirm the user disappears from Firebase console → Authentication → Users.

If the picker shows and then fails with error 10 / DEVELOPER_ERROR, the SHA-1 for the key that signed that build is missing from Firebase.

Reference: [Capawesome Firebase Authentication guide](https://capawesome.io/blog/capacitor-firebase-authentication-guide/).
