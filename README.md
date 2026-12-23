# Vibe2A for Codex

Grade a public page, compare sites, or turn a report into tested edits in the current project. Adapted from [TriFused’s Claude plugin](https://github.com/Trifused/vibe2a-claude) under the MIT license.

## Install

Use a Codex CLI with `codex plugin marketplace add` support:

```sh
codex plugin marketplace add Trifused/vibe2a-codex
codex plugin add vibe2a@trifused
codex mcp list
```

To try a local copy instead, run `codex plugin marketplace add "$PWD"` in a
clone of this repository.

Look for an enabled Vibe2A endpoint. The public service works without OAuth, so the Auth column may show Unsupported. Start a new Codex session in your website project and select vibe2a from the skills menu.

| Prompt | Result |
|---|---|
| `$vibe2a example.com` | Grade, category scores, report link and priority fixes |
| `$vibe2a` | Find the public URL in project settings |
| `$vibe2a ai example.com` | Review crawler access, markup and AI readiness |
| `$vibe2a compare example.com example.org` | Compare category scores |
| `$vibe2a fix` | Plan local edits, implement approved changes and run relevant checks |

After deploying, ask Codex to regrade the same URL with forceRefresh and compare against the original report in the conversation.

## Data and limits

The plugin sends public URLs and issue queries to [Vibe2A](https://vibe2a.com/privacy). Reports may have shareable links. Avoid private URLs and tokens. The skill uses two server tools, `grade_site` and `get_issue_fix`. The server lists others, but `compare_websites` and `analyze_ai_readiness` read a different grader's results, so the skill doesn't use them. For crawler access, `$vibe2a ai` reads the site's public `robots.txt`. If MCP is unavailable, the optional grade fallback downloads and runs the vibe2a npm CLI with Node 18+. Rate limits apply.

To uninstall, run `codex plugin remove vibe2a@trifused`. If no other plugins use this marketplace, run `codex plugin marketplace remove trifused`.
