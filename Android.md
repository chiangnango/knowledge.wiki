### 1. Modularize code to improve build time.

https://developer.android.com/studio/build/optimize-your-build#create_libraries

Modularizing your code this way allows the build system to compile only the modules you modify and cache those outputs for future builds. It also makes parallel project execution more effective (when you enable that optimization).

* clean build / incremental build
* build cache & offlinemode
* gradle --profile to generate build report

https://proandroiddev.com/modular-architecture-for-faster-build-time-d58397cb7bfe

### 2. 