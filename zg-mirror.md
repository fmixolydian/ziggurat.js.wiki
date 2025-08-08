Added in *0.1.0*

## Methods

### `zg.mirror`

```ts
class zg.mirror {
    constructor(name: string, initial_value);
}
```

Container class for simple state management - upon setting (and initializing), the value of property `v` is synced across every `<zg-bind>` element whose `name` attribute equals the mirror's name.

## Example

```html
<p><zg-bind name=counter /></p>
<button onclick="count.v--">-</button>
<button onclick="count.v++">+</button>
```

```js
let count = zg-mirror('counter', 0)
```