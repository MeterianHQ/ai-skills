# Install for Cline

Copy both the rules file and the skills directory into your project root:

```bash
cp .clinerules your-project/
cp -r skills your-project/
```

Cline reads `.clinerules` and follows `!include` directives to load skill content
from the `skills/` directory.

## Verify

Ask Cline:

```
Audit my dependencies for vulnerabilities.
```

Cline should invoke the Meterian CLI and return a vulnerability report.
