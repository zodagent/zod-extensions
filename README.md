# zod-extensions

UI-side extensions for the zod apps. An extension is a packaged HTML/JS/CSS drop-in that the host app loads into a designated mount point.

Part of the [zodagent](https://github.com/zodagent) ecosystem. Distinct from:

- [`zod-plugins`](../zod-plugins) — runtime hooks into the agent / data layer
- [`zod-skills`](../zod-skills) — capabilities agents adopt

## Status

Scaffolding.

## Extension shape

```
extensions/<name>/
  extension.json          -- manifest (id, name, mount, slots, permissions)
  index.html              -- entry fragment
  style.css
  app.js                  -- uses zinc/ztore/zixi
  vendors/                -- local copies of vendor libs (or shared)
```

`extension.json` example:

```json
{
  "id": "my-extension",
  "name": "My Extension",
  "mount": "#extensions-slot",
  "slots": ["sidebar", "navbar", "main"],
  "permissions": ["storage", "fetch"],
  "version": "0.1.0"
}
```

## Loading

The host app fetches the extension's `index.html` and injects it into the mount point. Extension code uses the same `z-*` and `zx-*` conventions as the host so it inherits reactivity, fragment swaps, and the store.
