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