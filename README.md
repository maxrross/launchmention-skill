# LaunchMention

[LaunchMention](https://launchmention.com/) is a software directory for people and AI agents. This repository contains its [directory skill](skills/launchmention/SKILL.md), [launch preparation skill](skills/launch-prep/SKILL.md) and the [remote MCP server description](server.json).

## Prepare a product launch

[Read the launch preparation skill](skills/launch-prep/SKILL.md) and copy it into your agent’s skills directory under `launch-prep/`. Try “Prepare my app for launch. Check the first visit on desktop and mobile, capture screenshots, write the listing and find three relevant questions from potential users.”

The skill works with a public website or a local preview. It asks your agent to create a folder with the assets that it can verify, a report and a JSON file. It requires no directory account. The available browser and file tools determine which assets your agent can create.

## Compare products in your browser

[Filter software by platform, export format or feature](https://launchmention.com/find?utm_source=github_skill#requirements). For example, select Linux and GIF to find screen recorders that can export an animation.

- [Check an Insomnia export](https://launchmention.com/alternatives/insomnia?utm_source=github_skill#check-export) before moving to Bruno. Count requests, environments and scripts without uploading your file.
- [Find a Calendly alternative](https://launchmention.com/alternatives/calendly?utm_source=github_skill#calendar-finder) that checks for conflicts across calendars.
- Compare two quotes for [Clerk authentication](https://launchmention.com/products/clerk?utm_source=github_skill#estimate) or [ElevenLabs transcription](https://launchmention.com/products/elevenlabs?utm_source=github_skill#estimate) using your own usage and rates.
- [Compare Supabase, Neon and Nhost](https://launchmention.com/alternatives/supabase?utm_source=github_skill#requirements) if you need database branches or authentication.
- [Compare Vercel, Netlify, Render and Railway](https://launchmention.com/alternatives/vercel?utm_source=github_skill#requirements) if your app needs preview deployments or a background worker.

## Try it

Connect an MCP client to `https://launchmention.com/mcp` using Streamable HTTP. You can also review the directory SKILL.md and copy it into your client’s skills directory under `launchmention/`. There are no local scripts, hooks, binaries or runtime dependencies in this repository.

- “Find a tool for monitoring API uptime. Which requirements are missing from the top matches?”
- “Compare the caption export options for Descript and VEED. Show me the sources.”
- “Check if my product is already listed on LaunchMention. Show me a draft before saving anything.”

## Connect one client

Start with one connection to avoid duplicate tools. Review the [skill](skills/launchmention/SKILL.md) and the manifest for your client before enabling it.

| Client | Connection |
| --- | --- |
| Claude Code | Use `/plugin marketplace add maxrross/launchmention-skill` followed by `/plugin install launchmention@launchmention-tools`. This is the project’s own catalog. |
| Gemini CLI | Run `gemini extensions install https://github.com/maxrross/launchmention-skill` and review the requested server. |
| Cursor and compatible clients | Import the [MCP configuration](mcp.json) into your project's existing server settings. Preserve your other servers. |
| Any Streamable HTTP client | Server URL `https://launchmention.com/mcp` with no authentication. |

The manifests point only to LaunchMention. The remote service uses task vocabulary and public listing evidence. It does not run language models. Your client may have its own usage terms and costs.

## Reproduce a search result

Try the [first query](https://launchmention.com/api/products?q=transcribe+a+podcast+with+speaker+labels) and its [alternate wording](https://launchmention.com/api/products?q=transcribe+a+podcast+and+identify+speakers). Compare `results[0].slug` and `results[0].unmatched`. A matching word is a reason to check the linked documentation. It does not prove a tool works for your use case.

See [12 paired searches](https://launchmention.com/research/product-search), [check a listing](https://launchmention.com/check) or [compare mentions with source links in an answer](https://launchmention.com/visibility). The citation checker runs locally in your browser.

## What gets shared

Search queries and tool arguments go to LaunchMention. Keep confidential information out of them. Eight tools read or validate data. Only `prepare_submission` saves a draft. The review link is private and expires in 48 hours. A founder completes the form and confirms by email before editorial review.

Review the [agent guide](https://launchmention.com/agents), [editorial method](https://launchmention.com/methodology) and [privacy notice](https://launchmention.com/privacy). You can compare the file with the [published digest](https://launchmention.com/.well-known/agent-skills/index.json). Review changes before updating a pinned version.

## Security

Send security reports privately using the [security contact](https://launchmention.com/contact). Keep draft URLs, status tokens and personal data out of public issues.

Maintained by the LaunchMention editorial team.

## License and scope

The [MIT License](LICENSE) covers the public skill and connector files in this repository. The LaunchMention name, logo, other brand assets and website code are excluded. No trademark rights are granted.
