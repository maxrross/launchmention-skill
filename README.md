# LaunchMention

[LaunchMention](https://launchmention.com/) is a software directory for people and AI agents. This repository contains its [official Markdown skill](skills/launchmention/SKILL.md) and the [remote MCP server description](server.json).

## Try it

Connect an MCP client to `https://launchmention.com/mcp` using Streamable HTTP. You can also review the single SKILL.md and copy it into your client’s skills directory under `launchmention/`. There are no local scripts, hooks, binaries or runtime dependencies in this repository.

- “Find a tool for monitoring API uptime. Which requirements are missing from the top matches?”
- “Compare the caption export options for Descript and VEED. Show me the sources.”
- “Check if my product is already listed on LaunchMention. Show me a draft before saving anything.”

## What gets shared

Search queries and tool arguments go to LaunchMention. Keep confidential information out of them. Eight tools read or validate data. Only `prepare_submission` saves a draft. The review link is private and expires in 48 hours. A founder completes the form and confirms by email before editorial review.

Review the [agent guide](https://launchmention.com/agents), [editorial method](https://launchmention.com/methodology) and [privacy notice](https://launchmention.com/privacy). You can compare the file with the [published digest](https://launchmention.com/.well-known/agent-skills/index.json). Review changes before updating a pinned version.

## Security

Send security reports privately using the [security contact](https://launchmention.com/contact). Keep draft URLs, status tokens and personal data out of public issues.

Maintained by the LaunchMention editorial team.
