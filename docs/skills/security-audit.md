# Security Audit

The `meterian:security-audit` skill audits your project's open-source dependencies
for known vulnerabilities and offers to fix them.

## What it does

### Mode A — Full project audit

When you ask "audit my dependencies" or "scan this project", the skill:

1. Finds all manifest files in the workspace
2. Resolves exact installed versions, from lock files when available (including
   transitive dependencies), or from manifest version ranges otherwise
3. Sends all dependencies to the Meterian CLI in one batch call
4. Presents results as a table with severity, CVE ID, and safe versions

```
## Meterian Security Audit Report

| Package | Version | Severity | ID             | Safe Versions |
|---------|---------|----------|----------------|---------------|
| lodash  | 4.17.15 | HIGH     | CVE-2021-23337 | 4.17.21       |

1 vulnerability found across 42 packages (41 clean).
```

If no vulnerabilities are found: `✅ No vulnerabilities detected across N packages.`

### Mode B — Ad-hoc query

Ask "Is express 4.17.1 safe?" or "What CVEs affect log4j 2.14.1?" — the skill
looks up that specific package and reports inline.

### Mode C — Remediation

After an audit, the skill offers to fix vulnerable packages:

- **Patch-level upgrades** are applied automatically
- **Minor or major upgrades** are shown first and require your confirmation

After applying fixes, the skill re-runs the audit to confirm all packages are clean.

## Audits that start without a direct request

When you ask your assistant to read or change a manifest file, it can also start
an audit. The assistant makes this decision, so it is not guaranteed. To be sure,
ask "audit my dependencies".

The skill does not monitor your files. If you open or change a manifest file in
your editor, that action alone does not start an audit.

This behaviour applies to these files:

`package.json` · `package-lock.json` · `yarn.lock` · `pnpm-lock.yaml` ·
`requirements.txt` · `Pipfile` · `pyproject.toml` · `poetry.lock` · `uv.lock` ·
`pom.xml` · `build.gradle` · `build.gradle.kts` · `Cargo.toml` · `Cargo.lock` ·
`composer.json` · `composer.lock` · `Gemfile` · `Gemfile.lock` ·
`go.mod` · `go.sum` · `*.csproj` · `conanfile.txt` · `conanfile.py` ·
`pubspec.yaml` · `pubspec.lock` · `project.clj` · `deps.edn` ·
`Package.swift` · `Package.resolved`

## Relationship to Reachability Analysis

After finding vulnerabilities, the skill offers to run a
[Reachability Analysis](reachability-analysis.md) to determine which of them are
actually exploitable in your codebase.
