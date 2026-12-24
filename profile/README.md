<p align="center">
  <img src="assets/banner.png" alt="JSONBro Labs. Open-source tools for JSON." width="100%">
</p>

<p align="center">
  We make tools to format, explore, search and compare JSON.<br>
  They repair what's broken, tell you what they changed, and get out of the way.
</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=LucianDCrainic.jsonbro"><strong>Get the VS Code extension</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/jsonbro-labs/JSONBro">Source</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/jsonbro-labs/JSONBro/issues">Report a problem</a>
</p>

---

### What it does

You paste this:

```js
{name: 'Ada', admin: True, tags: ['json', 'bro',]}
```

You get this, and a list of every repair:

```json
{
  "name": "Ada",
  "admin": true,
  "tags": [
    "json",
    "bro"
  ]
}
```

### Projects

| Project | What it is | Status |
|---|---|---|
| [**JSONBro**](https://github.com/jsonbro-labs/JSONBro) | The VS Code extension. Format JSON, see it as a tree or a graph, and compare two documents by structure. | [On the Marketplace](https://marketplace.visualstudio.com/items?itemName=LucianDCrainic.jsonbro) |
| [**core**](https://github.com/jsonbro-labs/core) | The Rust engine being built to power every JSONBro tool. | In development |

### Get started

In VS Code, press <kbd>Ctrl</kbd>+<kbd>P</kbd> (<kbd>⌘</kbd>+<kbd>P</kbd> on a Mac) and paste:

```
ext install LucianDCrainic.jsonbro
```

Found a bug, or JSON it can't fix? [Open an issue](https://github.com/jsonbro-labs/JSONBro/issues) and
include a sample, without any private data.
