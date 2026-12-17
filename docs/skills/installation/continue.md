# Install for Continue.dev

Copy the rules directory into your project root:

```bash
cp -r .continue your-project/
```

Continue reads rule files from `.continue/rules/` and applies them based on the
`globs` and `alwaysApply` frontmatter settings in each file.

## Verify

Ask Continue:

```
Audit my dependencies for vulnerabilities.
```

Continue should invoke the Meterian CLI and return a vulnerability report.
