# design-preact

The Preact design adapter as a plugin. It is the same adapter that ships built in to the IDE, the Code Agent and the CLI (generated from it by `scripts/build-design-adapter-plugins.mjs`). Install it to get adapter updates before the next app release: when both are present, the higher version wins and Design Mode shows "(plugin: design-preact)".

## What it contains

- `adapter/preact.json`: detection rules, the dev server, click-to-source mappings, styling and token sinks, promote targets and the production strip check.
- `skills/preact-design/SKILL.md`: the stack's edit rules, given to the agent for Design Mode edits.
- `fixtures/preact/fixture.json`: the fixture `aotus plugin test` checks the adapter against, with its project, rendered pages and production output inlined as text maps (the package carries no stack source files).

## Helpers

Click-to-source helpers (`aotus design helpers install`): `react-vite` (aotus-source-vite.mjs, aotus-source-babel.cjs). Their code ships with the apps; this plugin only names them, and nothing is installed without your approval.

## Test

```sh
aotus plugin test catalog/plugins/design-preact
```

It runs nothing by default. `--run` and `--run-build` start the dev server or the build in a copy of the fixture, for an installed, trusted plugin only.
