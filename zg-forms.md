Added in *0.1.0*

When imported, replaces all `zg-submit` attributes of forms with a `onsubmit` method which calls the function specified in `zg-submit`, with the result of `zg.formdata` on the form as an argument.

> [!NOTE]  
> The default behaviour of the form is cancelled.

## Methods

### `zg.formdata`

```ts
function zg.formdata(element: HTMLFormElement);
```

Returns an object with a getter and setter for every input in the `element` form.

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
