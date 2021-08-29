### buildString / buildMap / buildList
kotlin style builder

```kotlin
StringBuilder.kt

@SinceKotlin("1.1")
@kotlin.internal.InlineOnly
public inline fun buildString(capacity: Int, builderAction: StringBuilder.() -> Unit): String {
    contract { callsInPlace(builderAction, InvocationKind.EXACTLY_ONCE) }
    return StringBuilder(capacity).apply(builderAction).toString()
}

// buildString
val result = buildString {
    append("abc")
    append("def")
}
```

```kotlin
@OptIn(ExperimentalStdlibApi::class)
// buildMap
val map = mapOf("key2" to "value2")
buildMap<String, String> {
    put("key1", "value1")
    putAll(map)
}

// buildList
buildList {
    add("abc")
}
```
