### Feedback building the App as of 2016-11-09

* Using Android Studio 2.2.2 on Windows 10 with NDK 13.1.something
* Configured an external Oracle JDK 8 (u92) at first; embedded JDK still built fine afterwards despite initial bad results
* Upgrade `build.gradle` files to `compileSdkVersion 24` and `buildToolsVersion "24.0.3"` (meets requirements for android-image-cropper:2.2.5, backported from [fork](https://github.com/diewland/poster-call))
* Use `classpath 'com.android.tools.build:gradle:2.2.2'` -- Add `jcenter()` repo to tess-two's build.gradle (mavencentral outdated?)
* `compile 'com.android.support:appcompat-v7:24.+'` where applicable
* I thought it would do it automatically, but I had to ndk-build the native libraries. Modify `libs/tess-two/jni/Application.mk` `NDK_TOOLCHAIN_VERSION := 4.9`, open cmd prompt and chdir, and run toolchain's `ndk-build.cmd`.
* Added `SLAVE_AAPT_TIMEOUT` in Windows user environment variable with value: 30
* Analyze APK shows stuff in `lib/armeabi-v7a/*.so` `lib/x86/*.so` etc.


