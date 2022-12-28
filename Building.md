Auxio relies on an (often mutating) range of extensions to ExoPlayer to function. This can made the build process somewhat involved. This page serves as a guide on how to properly build the app.

#### Linux & MacOS

On Linux and MacOS, the [prebuild.py](https://github.com/OxygenCobalt/Auxio/blob/dev/prebuild.py) script can be ran to make the components required for the app.

#### Windows

On Windows, [prebuild.py](https://github.com/OxygenCobalt/Auxio/blob/dev/prebuild.py) is not supported, so it must be done manually. This tutorial is written under the assumption that Windows Powershell is used with `git` and `curl` installed.

1. Download the R21 Android NDK from [here](https://github.com/android/ndk/wiki/Unsupported-Downloads#r21e) this is the latest NDK supported by the FLAC extension. 
2. Clone [Auxio's Fork of ExoPlayer](https://github.com/OxygenCobalt/ExoPlayer) to a suitable location. `cd` into the cloned repository.
3. Run `git checkout auxio` in order to build the patched version of ExoPlayer used in the app. If this is not done, features like multi-value ID3v2 tags will not be supported.
4. Run `cd extensions/flac/src/main/jni` to enter the FLAC extension build folder. Auxio requires this extension in order to support FLAC files below Android 8.1. 
5. Run `curl https://ftp.osuosl.org/pub/xiph/releases/flac/flac-1.3.2.tar.xz" | tar xJ && mv "flac-1.3.2" flac` to clone LibFLAC into the build folder.
6. Run `PATH_TO_YOUR_NDK/ndk-build APP_ABI=all -j4` to build the FLAC extension's native code.
7. Run `cd ../../../../../` to return to the root directory.
8. Build the FLAC Extension and the custom extractor component with `./gradlew.bat extension-flac:bundleReleaseAar` and `./gradlew.bat library-extractor:bundleReleaseAar`.
9. Run `cp $PATH_TO_EXOPLAYER/extension/flac/buildout/outputs/aar/extension-flac-release.aar $PATH_TO_AUXIO_SOURCE/app/libs` and `cp $PATH_TO_EXOPLAYER/library/extractor/buildout/outputs/aar/extension-flac-release.aar $PATH_TO_AUXIO_SOURCE/app/libs` to copy the built components into Auxio's source code.
10. Run `./gradlew.bat installDebug` to install a debug version to your device, `./gradlew.bat installRelease` to make an (unsigned) release build, or open the project in Android Studio to start writing code.