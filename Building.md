# Build Requirements
Ensure you have:
* JDK
* Node v14.18.1 (nvm is suggested to manage node versions)
* Android SDK for Android or XCode for iOS
* AWS API Key (**this it not committed to the repo and you will need to ask us for it**)

If building on Android, you will likely need to set the path the Android SDK. This can be done by setting ```sdk.dir=path/to/sdk``` in `android/local.properties` or by setting `ANDROID_SDK_ROOT=path/to/sdk` in `~/.bashrc` or equivalent.
# Running
Metro should be started using ```npx react-native start```  
Then, assuming you have an Android device set-up, you can simply run ```npx react-native run-android```

If you get an error about missing fonts, run ```react-native link``` in the root directory.

See https://reactnative.dev/docs/environment-setup for more information