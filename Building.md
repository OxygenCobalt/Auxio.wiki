Auxio relies on an (often mutating) range of extensions to ExoPlayer to function. This can made the build process somewhat involved. This page serves as a guide on how to properly build the app.

#### Linux & MacOS

On Linux and MacOS, the app can be built as follows:
1. Download the R21 Android NDK from [here](https://github.com/android/ndk/wiki/Unsupported-Downloads#r21e). This is the latest NDK supported by the FLAC extension. 
2. Clone the [Auxio](https://github.com/OxygenCobalt/Auxio) repository. This tutorial assumes that the `master` branch is used.
3. Run `python3 prebuild.py` to automatically clone and build the extensions required. If prompted, select the r21 NDK that you just installed.
4. Run `./gradlew installDebug` to install a debug version to your device, `./gradlew installRelease` to make an (unsigned) release build, or open the project in Android Studio to start writing code.

#### Windows

On Windows, pre-build script is not supported, so it must be done manually. This tutorial is written under the assumption that Windows Powershell is used with `git` and `curl` installed.

1. Download the R21 Android NDK from [here](https://github.com/android/ndk/wiki/Unsupported-Downloads#r21e). This is the latest NDK supported by the FLAC extension. 
2. Clone the [Auxio](https://github.com/OxygenCobalt/Auxio) repository. This tutorial assumes that the `master` branch is used.
3. Clone [Auxio's Fork of ExoPlayer](https://github.com/OxygenCobalt/ExoPlayer) to a suitable location. `cd` into the cloned repository.
4. Run `git checkout auxio` in order to switch to the patched version of ExoPlayer used in the app. If this is not done, features like multi-value D3v2 tags will not be supported.
6. Run `cd extensions/flac/src/main/jni` to enter the FLAC extension build folder. Auxio requires this extension in order to support FLAC files below Android 8.1. 
7. Run `curl https://ftp.osuosl.org/pub/xiph/releases/flac/flac-1.3.2.tar.xz" | tar xJ && mv "flac-1.3.2" flac` to clone LibFLAC into the build folder.
8. Run `PATH_TO_YOUR_NDK/ndk-build APP_ABI=all -j4` to build the FLAC extension's native code.
9. Run `cd ../../../../../` to return to the root directory.
10. Build the FLAC Extension and the custom extractor component with `./gradlew.bat extension-flac:bundleReleaseAar` and `./gradlew.bat library-extractor:bundleReleaseAar`.
11. Run `cp $PATH_TO_EXOPLAYER/extension/flac/buildout/outputs/aar/extension-flac-release.aar $PATH_TO_AUXIO_SOURCE/app/libs` and `cp $PATH_TO_EXOPLAYER/library/extractor/buildout/outputs/aar/extension-flac-release.aar $PATH_TO_AUXIO_SOURCE/app/libs` to copy the built components into Auxio's source code.
12. Run `./gradlew.bat installDebug` to install a debug version to your device, `./gradlew.bat installRelease` to make an (unsigned) release build, or open the project in Android Studio to start writing code.