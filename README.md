# Hirings AI SDK

Use the JavaScript or Python client to discover and run Hirings AI's public website tools. The examples below do not need an account or API key.

## JavaScript (Node.js 18+)

```sh
npm install hiringsai@0.2.3
```

Save as `convert.mjs`, then run `node convert.mjs`:

```js
import { HiringsAI } from 'hiringsai';

const client = new HiringsAI();
const tool = await client.getTool('currency-unit-converter');
const output = await client.runTool(tool.slug, {
  family: 'length', value: '2', from: 'km', to: 'm',
});
console.log(output.result);
```

## Python (3.8+)

```sh
python -m pip install hiringsai==0.1.1
```

```python
from hiringsai import HiringsAI

client = HiringsAI()
tool = client.get_tool('currency-unit-converter')
output = client.run_tool(tool['slug'], {
    'family': 'length', 'value': '2', 'from': 'km', 'to': 'm',
})
print(output['result'])
```

Both examples print `2 km = 2,000 m`. For current tool metadata and input schemas, use the [live API catalog](https://hiringsai.com/api/v1/tools).

Packages: [npm](https://www.npmjs.com/package/hiringsai) · [PyPI](https://pypi.org/project/hiringsai/). Further reading: [Developer docs](https://hiringsai.com/developers/) · [MCP server](https://github.com/hiringsai/hiringsai-mcp).
