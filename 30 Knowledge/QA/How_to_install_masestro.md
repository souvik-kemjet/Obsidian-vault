
# **What is Maestro?**
Maestro is a mobile app testing automation tool that allows you to test your app's complete user journeys without writing complicated automation code.

For example, imagine your app has this flow:

1. Open the application.
2. Enter mobile number.
3. Enter OTP.
4. Login.
5. Navigate to Profile.
6. Update the user's name.
7. Verify that the name was updated successfully.

You can automate this entire flow using Maestro.

**The interesting part:** Maestro uses simple YAML files to define test cases instead of requiring you to write extensive Java or Python code.


---
### **Example Maestro test**

Create a file called `login.yaml`:
```YAML
appId: com.example.myapp
---
- launchApp

- tapOn: "Mobile Number"
- inputText: "9876543210"

- tapOn: "Continue"

- assertVisible: "Enter OTP"
```

Run it using:
```bash
maestro test login.yaml
```
Maestro will interact with your application on an emulator or connected physical device and execute the steps.

Maestro also supports reusable subflows, JavaScript expressions, and automatic waiting for UI elements.

---

# **How to install Maestro**

Maestro requires **Java 17 or higher**. Make sure Java is working before installing it.
### **Option A: Windows**
1. Download the latest Maestro CLI ZIP from the [official GitHub releases](https://github.com/mobile-dev-inc/Maestro/releases?utm_source=chatgpt.com).
2. Extract it into:
	```bash
	C:\maestro
	```

3. Add this folder to your Windows PATH:
	```bash
	C:\maestro\bin
	```
4. Restart your terminal.
5. Verify installation:
```bash
maestro --help
```


### **Option B: macOS**

If you have Homebrew:
```bash
brew tap mobile-dev-inc/tap
brew install mobile-dev-inc/tap/maestro
```
Alternatively:
```bash
curl -fsSL "https://get.maestro.mobile.dev" | bash
```

**Option C: Ubuntu/Linux**
```bash
sudo apt update
sudo apt install openjdk-17-jdk
```
Then install Maestro:
```bash
curl -fsSL "https://get.maestro.mobile.dev" | bash
```
These are the documented installation approaches.

## **4. Verify Maestro installation**
Run:
```bash
maestro --version
```
And:
```bash
maestro --help
```
If these commands work, your Maestro CLI is installed.

## **5. What else do you need for Android testing?**

For Android automation, you'll generally need:
```
|Requirement|Purpose|
|---|---|
|Java 17+|Runs Maestro CLI|
|Android Studio|Android emulator and SDK|
|Android SDK Platform Tools|Provides ADB|
|Maestro CLI|Executes automated tests|
|APK|Your application to test|
```


