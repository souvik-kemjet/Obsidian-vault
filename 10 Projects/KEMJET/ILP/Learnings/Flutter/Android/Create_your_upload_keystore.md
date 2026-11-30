
### 1. Create your upload keystore

In PowerShell, run:
```bash
keytool -genkeypair -v -keystore "$env:USERPROFILE\upload-keystore.jks" -storetype JKS -keyalg RSA -keysize 2048 -validity 10000 -alias upload
```
Answer the prompts and keep the passwords safe. If asked for the key password, pressing Enter uses the keystore password. Verify the key was created:


```bash
keytool -list -v -keystore "$env:USERPROFILE\upload-keystore.jks" -alias upload
```

Keep the `.jks` file and passwords private, with a secure backup. **Do not commit or send them.**


### 2. Add the local signing properties

If they match, copy `android/key.properties.example` to `android\key.properties`:
```powershell
Copy-Item android\key.properties.example android\key.properties
```

Create `android\key.properties` with:
```bash
storePassword=YOUR_KEYSTORE_PASSWORD
keyPassword=YOUR_KEY_PASSWORD
keyAlias=upload
storeFile=C:\\Users\\ASUS\\upload-keystore.jks
```
Replace the passwords and path with your actual values. The project already excludes this file and `.jks` files from Git in `android/.gitignore`.


### 3. Configure the Android release build
In `build.gradle.kts`, load `android\key.properties`, create a `release` signing config from those values, and change the release build from the current **debug** signing config to that `release` config. Do this only after the properties file exists; don’t leave the release build using the debug key.

Then build the Play Store bundle:
```bash
flutter build appbundle --release
```
Upload the generated `build\app\outputs\bundle\release\app-release.aab` to Play Console, and opt into Play App Signing during the setup.




