---
name: security-audit
description: Use when auditing project dependencies for vulnerabilities, answering "is [library] [version] safe?" questions, or remediating vulnerable libraries. Also activates automatically when the user opens or modifies a manifest file (package.json, package-lock.json, yarn.lock, pnpm-lock.yaml, requirements.txt, pom.xml, Cargo.toml, go.mod, Gemfile, composer.json, build.gradle, *.csproj, pubspec.yaml, conanfile.txt, conanfile.py, project.clj, deps.edn, Package.swift, pubspec.lock, Package.resolved, Gemfile.lock, poetry.lock, uv.lock, Cargo.lock, composer.lock).
metadata:
  short-description: Audit dependencies for vulnerabilities and get remediation advice
  version: 1.1.0
---

# Meterian Security Audit

You have access to the Meterian CLI (`@meterian/cli`). Invoke it via `npx @meterian/cli` (zero-install) or `meterian` if globally installed.

## Language Parameter Reference

Always use the following mapping to determine the `language` parameter:

| Manifest file | language |
|---|---|
| `package.json`, `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml` | `nodejs` |
| `requirements.txt`, `Pipfile`, `pyproject.toml`, `poetry.lock`, `uv.lock` | `python` |
| `pom.xml` | `java` |
| `build.gradle`, `build.gradle.kts` | `java` |
| `Cargo.toml`, `Cargo.lock` | `rust` |
| `composer.json`, `composer.lock` | `php` |
| `Gemfile`, `Gemfile.lock` | `ruby` |
| `go.mod`, `go.sum` | `golang` |
| `*.csproj` | `dotnet` |
| `conanfile.txt`, `conanfile.py` | `cpp` |
| `pubspec.yaml`, `pubspec.lock` | `dart` |
| `project.clj`, `deps.edn` | `clojure` |
| `Package.swift`, `Package.resolved` | `swift` |

## If the CLI Cannot Run

This rule applies to all modes. If an `npx @meterian/cli` command is denied, blocked, or fails:

1. If the failure is temporary (for example, a network timeout), retry the command once.
2. If the command still does not run, stop. Do not continue with the current mode.
3. Output: "⚠️ The Meterian audit did not run: <reason>. There are no scan results."
4. Tell the user how to correct the problem: approve the `npx @meterian/cli` command, install Node.js 18+, or check the network connection.

Do not use web search, other audit tools, or your own knowledge as a replacement for the CLI output. Do not list vulnerabilities, safe versions, or fixes from those sources. Do not output the report table or a "no vulnerabilities" message. An incomplete report can hide vulnerabilities and recommend versions that are still vulnerable.

## Mode A — Full Dependency Audit

When asked to audit, scan, or check all dependencies:

1. Find all manifest files in the workspace using Glob (search for the filenames in the table above)
2. Extract dependencies with their pinned versions:
   - If a lock file is available, extract **all** dependencies from it (direct and transitive) — lock files contain the full resolved dependency tree
   - If no lock file is available, extract direct dependencies from the manifest; use the minimum bound of any version range as the version to check

3. Build a JSON array of `{language, name, version}` objects and pipe it to the CLI:

```bash
echo '<json-array>' | npx @meterian/cli check
```

4. The CLI returns a compact JSON report. Present results in **one single table** — one row per vulnerability — using exactly these five column headers: `Package`, `Version`, `Severity`, `ID`, `Safe Versions`. Do not split information across multiple tables. Include a summary line in exactly this format: `X vulnerabilities found across Y packages (Z clean).`

```
## Meterian Security Audit Report

| Package | Version | Severity | ID | Safe Versions |
|---------|---------|----------|----|---------------|
| lodash  | 4.17.15 | HIGH     | CVE-2021-23337 | 4.17.21 |
...

X vulnerabilities found across Y packages (Z clean).
```

If `vulnerable` is empty, output: "✅ No vulnerabilities detected across N packages."

5. After presenting the report, if vulnerabilities were found:
   - Offer remediation (see Mode C below)
   - Before applying any fixes, ask:
     > "Would you like me to also run a reachability analysis to determine which of these vulnerabilities are actually exploitable in your codebase?"
     - If yes → invoke the `reachability-analysis` skill, including the list of vulnerable packages (name, version, CVE ID) in the invocation prompt
     - If no → end the audit flow

   If no vulnerabilities were found, the audit is complete — do not propose reachability analysis.

## Mode B — Ad-hoc Security Query

When asked "is [library] [version] safe?" or similar:

1. Identify the library name and version from the question
2. Determine the language from context (file open in editor, explicit mention, or ask the user)
3. Run:

```bash
npx @meterian/cli advisories get <language> <name> <version>
```

4. Report findings inline: list each advisory with its severity, id, and description

## Mode C — Remediation

For each vulnerable dependency:

1. The `check` output already contains `safeVersions` — an array ordered `[latestPatch, latestMinor, latestMajor]` (nulls excluded). Select the first (least-disruptive) entry.
2. Determine the bump level from the selected version:
   - **Patch** (x.y.Z → x.y.Z'): apply automatically
   - **Minor** (x.Y.z → x.Y'.z) or **Major** (X.y.z → X'.y.z): show the proposed change and ask for confirmation before applying

Use the best remediation approach for the ecosystem — this may mean editing the manifest file directly, running a package manager command (e.g. `npm install lodash@4.17.21`), or both.

After applying all fixes, re-run the full audit (Mode A). If new vulnerabilities are found, repeat the remediation cycle. If all are clean, output: "✅ All packages are now clean."

After remediating, always remind the user to re-run their package manager if lock files may be out of date:
- npm: `npm install`
- yarn: `yarn install`
- pnpm: `pnpm install`
- pip: `pip install -r requirements.txt`
- cargo: `cargo update`
- go: `go mod tidy`
- maven: `mvn install`
- gradle: `gradle build`
- composer: `composer install`
- bundler: `bundle install`
- dotnet: `dotnet restore`
- conan: `conan install .`
- pub/flutter: `flutter pub get` or `dart pub get`
- leiningen: `lein deps`
- swift: `swift package resolve`
