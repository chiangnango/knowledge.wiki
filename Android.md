## Unit Test
### 1. Failed to verify function's invoke() on Robolectric 4.3
https://github.com/robolectric/robolectric/issues/5076

Workaround to fix it:
```Kotlin
private interface NoParamReturnUnit : () -> Unit

val clickL: NoParamReturnUnit = mock()
// set it and capture it and call onClick to verify clickL is invoked
verify(clickL).invoke()
```

## UI Test
### 1. IdlingResource with RxJava
https://github.com/ReactiveX/RxAndroid/issues/149

If already use RxJava to handle async tasks, just do it in `@Before`, then don't need pollute source code.
```Kotlin
class RxEspressoScheduleHandler : Function<Runnable, Runnable> {

    val idlingResource = CountingIdlingResource("RxIdlingResource")

    override fun apply(runnable: Runnable): Runnable {
        return Runnable {
            idlingResource.increment()
            try {
                runnable.run()
            } finally {
                idlingResource.decrement()
            }
        }
    }
}

val rxEspressoScheduleHandler = RxEspressoScheduleHandler()
RxJavaPlugins.setScheduleHandler(rxEspressoScheduleHandler)
IdlingRegistry.getInstance().register(rxEspressoScheduleHandler.idlingResource)
```

## Build
### 1. Modularize code to improve build time.

https://developer.android.com/studio/build/optimize-your-build#create_libraries

Modularizing your code this way allows the build system to compile only the modules you modify and cache those outputs for future builds. It also makes parallel project execution more effective (when you enable that optimization).

* clean build / incremental build
* build cache & offlinemode
* gradle --profile to generate build report

https://proandroiddev.com/modular-architecture-for-faster-build-time-d58397cb7bfe 