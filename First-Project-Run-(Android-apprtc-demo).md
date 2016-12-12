### This is specially for Android developers:
1. First download the android sample for **apprtc** from [this link](https://chromium.googlesource.com/external/webrtc/+/61aeaf1f7dcab7db3ebdfe3403d2ba764af5162f/webrtc/examples/androidapp/) (it'll work with [appr.tc](https://appr.tc/))
2. Import in Android Studio (The downloaded project may be in old build system, so convert it to gradle build)
3. Download [WebRTC-Android-Learn](https://github.com/RWebRTC/WebRTC-Android-Learn) repository (It's not the recommended way but it'll kick you off in no time)
4. Create a directory named `jniLibs` in your `app/src/main` directory
5. Copy all `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64` or only the one which actually matches the target device processor architecture in your `jniLibs` folder from [this link](https://github.com/RWebRTC/WebRTC-Android-Learn/tree/master/RAppRTC/app/libs) or from your local `WebRTC-Android-Learn` repo.
6. Create a directory named `libs` (if already not present) in your `app` directory of your project.
7. Copy all `autobanh.jar`, `base_java.jar`, `libjingle_peerconnection_java.jar` in your `libs` folder from [this link](https://github.com/RWebRTC/WebRTC-Android-Learn/tree/master/RAppRTC/app/libs) or from your local `WebRTC-Android-Learn` repo.
8. Add these lines in your module level `build.gradle`
```groovy
dependencies {
    compile fileTree(include: ['*.jar'], dir: 'libs')
    ...
}
```
9. Build and run the app
10. Go to [https://appr.tc](https://appr.tc/)
11. Join to the same room from the app and browser
12. **Voila!**
