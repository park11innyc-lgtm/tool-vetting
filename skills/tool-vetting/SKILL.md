---
name: tool-vetting
description: Vet an AI tool, repo, package, MCP server or plugin before installing it, especially one seen in a promo video, post, listicle or AI suggestion. Checks claims against primary sources, treats star counts and benchmarks as unverified, confirms the package really exists, and traces where your data goes. Use when the user pastes a link to a tool or repo, asks "is this legit?", "should I install this?", or when an install is about to run on a suggestion.
---

# Tool vetting

Promo posts are ads. Their star counts, benchmarks and "replaces X" claims are routinely wrong, in both directions. Judge the tool from its source, not its pitch.

## Procedure

1. **Capture the claim.** Read the caption or post text first: it often names the exact repo. If it is a video and you can see frames or a transcript, read on-screen text too; it often carries the slug and numbers the audio drops. If you only read a caption, say the video wasn't watched.
2. **Find the primary source.** The actual repository, registry page, or vendor docs. Note: URL, stars, last push date, licence, open issue count, and who maintains it.
3. **Check every claim** in the pitch against that source. Mark each as confirmed, wrong, or unverifiable. A number you can't find in the source is unverified, not true.
4. **Check the package is real** (see `reference.md`). AI models invent plausible package names and attackers register them. A brand-new package with few downloads that matches a suggestion is a red flag.
5. **Trace the data.** Read the README, config defaults and the network calls in the code. Where do prompts, files, conversations or credentials go? Count a storage or memory backend as egress too: a "self-hosted" app whose memory lives in a vendor cloud sends your data to that vendor.
6. **Check overlap.** Does the user already have something that does this? Real and safe is still a skip if it duplicates what they run.
7. **Give a verdict** per item.

## Verdict table

| # | Item | Primary source | Stars / age | Data goes to | Verdict | Reason |
|---|---|---|---|---|---|---|

Verdicts: **Install** (safe, useful, no overlap), **Maybe** (useful but needs a check you couldn't do), **Skip** (real but not worth it here), **Don't** (unsafe, fake, or ships data out).

## Hard lines (recommend Don't)

- Sends conversation, transcript, file or customer content to a third-party endpoint the user didn't choose.
- Aggregator connectors that hold OAuth tokens for many apps in one third-party vault, unless the user already accepted that risk.
- Anti-bot, CAPTCHA-evasion or credential-harvesting tooling.
- Install scripts piped straight from the internet into a shell without a readable, pinned source.

## After the verdict

- This skill never installs anything. It hands the verdict to the user, who decides. If they install it themselves, suggest they read the files first, turn telemetry off and pin the version.
- Then ask what the idea is an instance of. Even a Skip can carry a concept worth applying elsewhere in the user's work. List those as concrete moves, not vibes.
