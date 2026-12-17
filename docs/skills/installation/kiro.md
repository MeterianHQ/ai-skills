# Install for Kiro

Kiro reads the Meterian `SKILL.md` files without changes. Install both skills,
because each skill uses the other.

## Kiro IDE

1. Open the **Agent Steering & Skills** section.
2. Click **+** and select **Import a skill**.
3. Select **Import skill from a repository URL**.
4. Import each of these URLs separately:

```
https://github.com/MeterianHQ/ai-skills/tree/main/skills/security-audit
https://github.com/MeterianHQ/ai-skills/tree/main/skills/reachability-analysis
```

Kiro does not accept the URL of the repository root.

## Kiro CLI

Copy both skill folders into your project root:

```bash
# from the ai-skills repo
mkdir -p your-project/.kiro/skills
cp -r skills/security-audit skills/reachability-analysis your-project/.kiro/skills/
```

To use the skills in all your projects, copy the folders into `~/.kiro/skills/`.

!!! note "Custom agents"
    Custom agents in the Kiro CLI do not load skills by default. Add the skills to
    the `resources` field of the agent:

    ```json
    "resources": ["skill://.kiro/skills/*/SKILL.md"]
    ```

## Approvals

Kiro can ask you to approve two actions: loading the skill, and running the
`npx @meterian/cli` command. Approve both. The audit cannot run without them.

In non-interactive runs (`--no-interactive`), Kiro denies an action that needs
approval. Allow both actions in your Kiro permission settings before you start.

## Verify

Ask Kiro:

```
Audit my dependencies for vulnerabilities.
```

Kiro should invoke the Meterian CLI and return a vulnerability report. You can
also type `/security-audit` or `/reachability-analysis`.
