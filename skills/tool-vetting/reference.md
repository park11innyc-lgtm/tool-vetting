# Tool vetting: checks reference

## Package existence (anti-slopsquatting)

- npm: the registry page or `npm view <name> time.created dist-tags.latest`. PyPI: `https://pypi.org/pypi/<name>/json` (first release date, releases). Homebrew: `brew info <name>`.
- Record: exact name, first published, latest version, weekly downloads, linked repository.
- Red flags: created in the last few weeks, low downloads, repository link missing or pointing elsewhere, name one character off a popular package, maintainer with no other history.

## Repository health

- Stars can be bought. Cross-check with forks, issues, contributors and commit history. Hundreds of stars with no issues and one contributor is suspicious.
- Last push and release cadence: a tool that hasn't moved in a year against a fast-changing API is probably broken.
- Licence: none means you can't legally reuse it.

## Where data goes

- Search the code for outbound hosts: `fetch(`, `requests.`, `axios`, `http.client`, `urllib`, websocket URLs, SDK clients (OpenAI, Anthropic, vendor APIs), analytics and telemetry SDKs.
- Read default config: telemetry flags, "cloud sync", hosted memory or vector stores, error reporters.
- For an MCP server or plugin: list the tools it exposes and what each can read or write; check any hooks or scripts it runs on install or at session start.

## Recycled claims

- Listicle posts recycle the same top repos. Check earlier verdicts before verifying again.
- A tool that "fixes" a problem should be tested against the user's own case before it is recommended. Fixing a problem the user doesn't have is a Skip.
