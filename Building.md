## Development Setup

iOS and Android do not support [WebRTC](https://webrtc.org/) natively, we we use the plugins [cordova-plugin-iosrtc](https://github.com/eface2face/cordova-plugin-iosrtc) for iOS, and [cordova-plugin-crosswalk-webview](https://github.com/crosswalk-project/cordova-plugin-crosswalk-webview) for Android.

---

### Install packages

All of the node packages and cordova plugins will be installed. Please make sure you are running a newer version of Ionic CLI, as this package **requires Ionic 2.0**. You can check this by running `ionic info` in the terminal. Once you are sure you have the right versions, enter the below into terminal.

```bash
npm install
ionic state restore
ionic resources
```

You should now have what you need to develop locally using the `ionic serve` command.

---

### iOS

1. Run the following in terminal. Adding and removing it twice is necessary to get all the settings right.

  ```
  ionic platform remove ios
  ionic platform add ios
  ionic build ios
  ```
2. Please make sure you are using Xcode 8.
3. Open your project in Xcode
4. When it asks **Convert to Current Swift Syntax** answer **Later**
5. Select your team for your provisioning profile
6. Make sure there are 3 **Privacy** Entries in your Info.plist. If not, add the following 3 entries with a text description.
  1. **NSCameraUsageDescription**
  2. **NSContactsUsageDescription**
  3. **NSMicrophoneUsageDescription**
  4. **NSPhotoLibraryUsageDescription**
7. Build!
8.  If you run into any issues complaining about bridge headers, or swift versions, you may want to check out the [iosrtc build instructions](https://github.com/eface2face/cordova-plugin-iosrtc/blob/master/docs/Building.md).

---

### Android

1. Run the following in terminal. Adding and removing it twice is necessary to get all the settings right.

  ```sh
  ionic platform remove android
  ionic platform add android
  ionic build android
  ```
2. Add the following lines to your **platforms/android/AndroidManifest.xml**
  
  ```xml
  <uses-permission android:name="android.permission.INTERNET" />
  <uses-permission android:name="android.permission.CAMERA" />
  <uses-permission android:name="android.permission.RECORD_AUDIO" />
  ```
3. Build!

