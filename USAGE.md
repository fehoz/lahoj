# Using lahoj

This usage guide shows how to run lahoj on JSON documents, from a one-off big watch check to a step in a CI job.

```sh
npx lahoj input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N documents |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
