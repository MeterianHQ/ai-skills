# Install for Cursor

In Cursor's plugin manager, point to the repository:

```
https://github.com/MeterianHQ/ai-skills
```

Cursor will fetch the plugin manifest from `.cursor-plugin/plugin.json` and
install the skills automatically.

## Verify

Ask Cursor:

```
Audit my dependencies for vulnerabilities.
```

Cursor should invoke the Meterian CLI and return a vulnerability report.
