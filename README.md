# content-catalog

The shared catalog of content tokens for the Bounded Systems repositories. It collects them from each repository that opts in with a `.string-audit.json` file.

```sh
GITHUB_TOKEN=... node aggregate.mjs
```

This writes `catalog.merged.json` and `grounding.merged.json`. A workflow runs it every weekday.

## Licence

[MIT](./LICENSE)
