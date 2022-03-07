# Build Requirements
Ensure you have:
* JDK
* Node v14.18.1 (nvm is suggested to manage node versions)
* Android SDK for Android or XCode for iOS
* AWS API Key (**this it not committed to the repo and you will need to ask us for it**)

# Running
Metro should be started using ```npx react-native start```  
Then, assuming you have an Android device set-up, you can simply run ```npx react-native run-android```

If you get an error about missing fonts, run ```react-native link``` in the root directory.

See https://reactnative.dev/docs/environment-setup for more information