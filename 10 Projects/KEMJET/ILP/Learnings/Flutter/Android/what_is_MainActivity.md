
## **1. What is MainActivity.kt?**

In a Flutter project, most of your application is written in Dart. However, Flutter sometimes needs to communicate with Android's native features.

**`MainActivity.kt` acts as a bridge between:**
- **Flutter (Dart):** Your app's user interface and business logic.
- **Android (Kotlin):** Android's native operating system features.

Your file extends `FlutterActivity`, which provides the Android activity that hosts your Flutter application.

---

## **2. Understanding your code**

### A. Package declaration
```kotlin
package com.kemjethimalog.nagalandilp
```
This identifies the Android package in which your `MainActivity` belongs.

### **B. Imports**
```kotlin
import android.view.WindowManager
import io.flutter.embedding.android.FlutterActivity
import io.flutter.embedding.engine.FlutterEngine
import io.flutter.plugin.common.MethodChannel
```


| Import            | Purpose                                     |
| ----------------- | ------------------------------------------- |
| `WindowManager`   | Controls Android window settings.           |
| `FlutterActivity` | Connects the Android activity with Flutter. |
| `FlutterEngine`   | Runs the Flutter application.               |
| `MethodChannel`   | Allows Dart and Kotlin to communicate.      |


---

### **C. Configure Flutter engine**
```kotlin
override fun configureFlutterEngine(flutterEngine: FlutterEngine) {
    super.configureFlutterEngine(flutterEngine)
```
This function runs when Flutter configures its engine.

You override it to register your own native Android functionality.


---
### **D. Create a MethodChannel**
```kotlin
MethodChannel(
    flutterEngine.dartExecutor.binaryMessenger,
    "ilp/secure_screen"
)
```
This creates a communication channel between Flutter and Kotlin.
**The channel name is:**
`ilp/secure_screen`
Your Flutter Dart code must use exactly the same channel name to communicate with this Kotlin code.


---
### **E. Handle method calls**
```kotlin
.setMethodCallHandler { call, result ->
    if (call.method != "setSecure") return@setMethodCallHandler result.notImplemented()
```
This checks which method Flutter wants to execute.

In your case, the supported method is:

`setSecure`

If Flutter calls another method, Kotlin returns `notImplemented()`.


---

### **F. Enable screenshot protection**
```kotlin
if (call.arguments == true)
    window.addFlags(WindowManager.LayoutParams.FLAG_SECURE)
```
This is the most important part.
When Flutter sends `true`, Android enables `FLAG_SECURE`.
`Protection enabled`
**It prevents:**
- Taking screenshots using normal Android screenshot methods.
- Screen recording through standard Android capture mechanisms.
- Displaying the app's protected content in the recent-apps preview.
- Capturing the protected window through standard non-secure screen-sharing mechanisms.


---

### **G. Disable screenshot protection**

```kotlin
else window.clearFlags(WindowManager.LayoutParams.FLAG_SECURE)
```
When Flutter sends `false`, Android removes screenshot protection.

`Protection disabled`

Users can again take screenshots and record the app normally, subject to other Android restrictions.


---

## **3. How it works in your Nagaland ILP application**

Imagine a user opens their ILP permit and displays the QR code.
![[Pasted image 20261130173239.png]]

