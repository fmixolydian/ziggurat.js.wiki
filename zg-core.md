Added in *0.1.0*

Contains all core Ziggurat functions; required by all other modules.

## Dependencies

- `imperative-html` 0.1.x

## Methods

### `zg.query`, `zg.queryone`, `zg.queryall`

```ts
function zg.query(selector: string);
function zg.queryone(selector: string);
function zg.queryall(selector: string);
```

Shorthand for `document.querySelector` and `document.querySelectorAll`.

### `zg.deepfind`

```ts
function zg.deepfind(data: object, path: string);
```

**Extracts** the period-separated value at `path` in `data`.

Raises an **`Error`** if there is no value at the specified path.