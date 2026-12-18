# tool-vetting

A Claude skill for vetting AI tools, repos, packages, MCP servers and plugins before you install them, especially ones you saw in a promo video or an AI suggestion.

It checks the pitch against the primary source, treats star counts and benchmarks as unverified, confirms the package really exists on its registry (slopsquatting), and traces where your data goes, including storage and memory backends. Output is one verdict table: Install, Maybe, Skip or Don't.

## Install

```
/plugin install tool-vetting --marketplace park11innyc-lgtm/tool-vetting
```

Or find it in the Claude plugin directory.

| Skill | Use |
|---|---|
| tool-vetting | Verify claims, package existence and data egress before an install |

No code ships: one skill and a reference file. MIT licence.
