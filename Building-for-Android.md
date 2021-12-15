Note: These build instructions are a work-in-progress.
### Dependencies
* [Android Studio](https://developer.android.com/studio)
* [NDK and CMake](https://developer.android.com/studio/projects/install-ndk)
* [Git](https://git-scm.com/download)
### Cloning Citra in Git
```
git clone --recursive https://github.com/citra-emu/citra-android.git
```
Citra by default will clone into -
* `C:\Users\<user-name>\citra-android` on Windows
* `~/citra-android` on Linux
* And wherever on macOS
### Building
1. On the start up dialog select "Open an Existing Project"
2. Select the `src/android` directory inside `citra-android`
3. In `build variants`, make sure you select `Release` as the Active build variant

 