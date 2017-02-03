## Development Setup

iOS and Android do not support [WebRTC](https://webrtc.org/) natively, we we use the plugins [cordova-plugin-iosrtc](https://github.com/eface2face/cordova-plugin-iosrtc) for iOS, and [cordova-plugin-crosswalk-webview](https://github.com/crosswalk-project/cordova-plugin-crosswalk-webview) for Android.

### Install packages

Adding and removing iOS twice is necessary to get all the Xcode settings right.

```sh
npm install
ionic state restore
ionic resources
```

### iOS

1. Run the following in terminal
  ```
  ionic platform remove ios
  ionic platform add ios
  ionic build ios
  ```
2. Please make sure you are using Xcode 8.
3. Open your project in Xcode
4. When it asks **Convert to Current Swift Syntax** answer
  - **Later**
5. Select your team for your provisioning profile
6. Make sure there are 3 **Privacy** Entries in your Info.plist. If not, add the following 3 entries with a text description.
  1. **NSCameraUsageDescription**
  2. **NSContactsUsageDescription**
  3. **NSMicrophoneUsageDescription**
7. Build!
8.  If you run into any issues complaining about bridge headers, or swift versions, you may want to check out the [iosrtc build instructions](https://github.com/eface2face/cordova-plugin-iosrtc/blob/master/docs/Building.md).


### Android

1. Run the following in terminal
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

