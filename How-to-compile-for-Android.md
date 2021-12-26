# Installing Instructions
1. Install [Android Studio](https://developer.android.com/studio)
2. Install [NDK r15c](https://github.com/android/ndk/wiki/Unsupported-Downloads) and unzip
3. Install [JDK](https://jdk.java.net/19/)
2. Enable `Android 4.4 (KitKat)` in **Appearance & Behavior -> System Settings -> Android SDK**
3. Enable **Android SDK Build-Tools & Android SDK Platform-Tools** in the `SDK Tools` tab

# Setup
First, run on a command line `lime setup android`.
* **Path to Android SDK: `bla bla bla\AppData\Local\Android\Sdk`**
* **Path to Android NDK: This should be where you installed NDK**
* **Path to Java JDK: Where you install your JDK**

# Test
Test Dot-Engine Android with `lime build android -final`

Thank you luckydog for making this documentation possible :)