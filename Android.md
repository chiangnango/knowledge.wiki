[Unit Test]
### 1. Failed to verify function's invoke() on Robolectric 4.3
https://github.com/robolectric/robolectric/issues/5076

We can use workaround to fix it:
```Kotlin
private interface NoParamReturnUnit : () -> Unit

val clickL: NoParamReturnUnit = mock()
// set it and capture it and call onClick to verify clickL is invoked
verify(clickL).invoke()
```

[UI Test]

[Build]
### 1. Modularize code to improve build time.

https://developer.android.com/studio/build/optimize-your-build#create_libraries

Modularizing your code this way allows the build system to compile only the modules you modify and cache those outputs for future builds. It also makes parallel project execution more effective (when you enable that optimization).

* clean build / incremental build
* build cache & offlinemode
* gradle --profile to generate build report

https://proandroiddev.com/modular-architecture-for-faster-build-time-d58397cb7bfe 