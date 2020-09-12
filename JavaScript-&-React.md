## JavaScript
### Equality Comparisons
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Equality_comparisons_and_sameness

Strict equality **===**

`Neither value is implicitly converted to some other value before being compared. If the values have different types, the values are considered unequal. If the values have the same type, are not numbers, and have the same value, they're considered equal. Finally, if both values are numbers, they're considered equal if they're both not NaN and are the same value, or if one is +0 and one is -0.`

Loose equality **==**

`compares two values for equality, after converting both values to a common type. After conversions (one or both sides may undergo conversions), the final equality comparison is performed exactly as === performs it.`


### form

1. from onSubmit event handler first call `event.preventDefault()` or default action would cause the page to reload.
```React
const addNote = (event) => {
    event.preventDefault()
    console.log('button clicked', event.target)
}
...
<form onSubmit={addNote}>
    <input/>
    <button type="submit">save</button>
</form>
```