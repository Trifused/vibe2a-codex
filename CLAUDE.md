# Handoff for Claude

This Codex port follows TriFused/vibe2a-claude **0.2.1**. Both use the remote MCP endpoint `https://vibe2a.com/api/mcp`; no backend change is needed.

- The Claude command is `/vibe2a`; Codex uses `$vibe2a`. Keep the two skills in step: `skills/vibe2a/SKILL.md` (Claude) and `plugins/vibe2a/skills/vibe2a/SKILL.md` (Codex). The Codex copy only drops Claude-only frontmatter (`user-invocable`, `argument-hint`) and swaps the command prefix.
- Keep client-specific manifests separate, and keep the MIT notice.
- Use only `grade_site` and `get_issue_fix`. `compare_websites` and `analyze_ai_readiness` read TriFused grader results and return "No grade found" for Vibe2A scans.

## Release checks

- Done in Claude Code: grade, compare, ai and the private-URL refusal, against the live server.
- Open: `fix` in a disposable project with a public preview (diff, tests, post-deployment refresh), and the same prompts in an interactive Codex session.
- Bump the version in both manifests for each release, and install from the published Git URL before announcing.
