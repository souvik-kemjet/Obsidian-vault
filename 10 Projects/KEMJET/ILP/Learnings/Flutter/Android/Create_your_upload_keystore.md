
### 1. Create your upload keystore

In PowerShell, run:
```bash
keytool -genkeypair -v -keystore "$env:USERPROFILE\upload-keystore.jks" -storetype JKS -keyalg RSA -keysize 2048 -validity 10000 -alias upload
```
Answer the prompts and keep the passwords safe. If asked for the key password, pressing Enter uses the keystore password. Verify the key was created:


```bash
keytool -list -v -keystore "$env:USERPROFILE\upload-keystore.jks" -alias upload
```

