Added in *0.1.0*

When imported, replaces all `zg-submit` attributes of forms with a `onsubmit` method which calls the function specified in `zg-submit`, with an object representing the form's values (consisting of both getters and setters) passed as a parameter.

> [!NOTE]  
> The default behaviour of the form is cancelled.

## Example

```html
<form zg-submit="add">
    <input type="number" name="a">
    <input type="number" name="b">
    <input type="text" name="result" readonly>
    <input type="submit">
</form>
```

```js
function add(data) {
    data.result = data.a + data.b
}
```