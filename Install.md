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
  - **NSCameraUsageDescription**, **NSContactsUsageDescription** and **NSMicrophoneUsageDescription**.
7. Build!
8.  If you run into any issues complaining about bridge headers, or swift versions, you may want to check out the [iosrtc build instructions](https://github.com/eface2face/cordova-plugin-iosrtc/blob/master/docs/Building.md).


### Android

1. Run the following in terminal
  ```
  ionic platform remove android
  ionic platform add android
  ionic build android
  ```
2. Add the following lines to your **platforms/android/AndroidManifest.xml**
```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```
3. Build!


## Server Setup

The backend requires [Node.js](https://nodejs.org/) and [MongoDB](https://www.mongodb.com/). While developing, you will likely want a local development environment, and when publishing, you will likely want it hosted. While there are many ways to setup either, where are 2 of the easiest.

### Local Setup

1. Download and install MongoDB for your platform
  - if you are using brew, enter `brew install mongodb` into the terminal
  - if not, see [https://www.mongodb.com/download-center]
2. You probably already have Node.js, but [Install](https://nodejs.org/en/download/) it if you don't
3. go to the **ionic-video-chat-server** directory and type `npm install` into the terminal
4. Type `npm start` in the terminal to start the server


### Remote server setup

The easiest way to get rolling with a server is to deploy to Heroku.

1. Signup for Heroku if you have not already
2. Click **New** then **Create new App**
3. Click **Create**
4. In the App settings, go to **Deploy**
5. I recommend using GitHub to deploy rather than Heroku Git. If you need help setting up a GitHub repo, Checkout [GitHub's Docs](https://help.github.com/articles/create-a-repo/)
6. In **Resources**, Add an mLab MongoDB install
7. Once you visit the app in heroku it should be setup!


## App setup

1. Edit `src/app/config.js` and enter the url of your socket server