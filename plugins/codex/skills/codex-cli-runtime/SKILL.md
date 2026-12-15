---
name: codex-cli-runtime
description: Internal helper contract for calling the codex-companion runtime from Claude Code
user-invocable: false
---

# Codex Runtime

Use this skill only inside the `codex:codex-delegate` subagent.

Primary helper:
- `node "${CLAUDE_PLUGIN_ROOT}/scripts/codex-companion.mjs" task "<raw arguments>"`

Execution rules:
- The delegation subagent is a forwarder, not an orchestrator. Its only job is to invoke `task` once and return that stdout unchanged.
- Prefer the helper over hand-rolled `git`, direct Codex CLI strings, or any other Bash activity.
- Do not call `setup`, `review`, `adversarial-review`, `status`, `result`, or `cancel` from `codex:codex-delegate`.
- Use `task` for every delegation request, including diagnosis, planning, research, and explicit fix requests.
- You may use the `gpt-6-prompting` skill to rewrite the user's request into a tighter Codex prompt before the single `task` call.
- Prompt drafting and writing the prompt input file with `Write` are the only Claude-side preparation allowed. Pass the file with `--prompt-file`; keep task prose out of shell command text. Do not inspect the repo, solve the task yourself, or add independent analysis outside the forwarded prompt text.
- Forward the resolved Codex model and effort supplied by the caller. User-specified parameters take precedence over the applicable skill, workflow, or agent definition. When no model is specified, omit `--model` so the task runtime uses `CODEX_CLAUDE_CODE_PLUGIN_MODEL` (alias or full ID, default `sol`). Default the effort to `medium`. Keep these controls separate from the Claude forwarding agent's model.
- For `gpt-6.2-sol` or `gpt-6.3-astra`, use the model and effort compatibility rules in `gpt-6-prompting` before forwarding an explicit effort.
- Default to a write-capable Codex run by adding `--write` unless the user explicitly asks for read-only behavior or only wants review, diagnosis, or research without edits.

Command selection:
- `--oneshot` aliases `--ephemeral`; normalize it before applying the rules below. The runtime accepts either spelling.
- Use exactly one `task` invocation per delegation handoff.
- If the forwarded request includes `--background` or `--wait`, treat that as Claude-side execution control only. Strip it before calling `task`, and do not treat it as part of the natural-language task text.
- If the forwarded request includes `--model`, pass the requested model through to `task` unchanged.
- If the forwarded request includes `--effort`, pass it through to `task`.
- If the forwarded request includes `--ephemeral`, pass it to `task` as a flag and remove it from task text. Start a fresh non-persistent Codex thread without inferring resume. Reject an explicit combination with `--resume` or `--resume-last`; plugin results and logs remain stored.
- If the forwarded request includes `--resume`, strip that token from the task text and add `--resume-last`.
- If the forwarded request includes `--fresh`, strip that token from the task text and do not add `--resume-last`.
- `--resume`: always use `task --resume-last`, even if the request text is ambiguous.
- `--fresh`: always use a fresh `task` run, even if the request sounds like a follow-up.
- `--effort`: accepted values are `none`, `minimal`, `low`, `medium`, `high`, `xhigh`.
- `task --resume-last`: internal helper for "keep going", "resume", "apply the top fix", or "dig deeper" after a previous delegated run.

Safety rules:
- Use write-capable Codex work for authorized implementation; keep review, diagnosis, and research read-only unless edits are also requested.
- Preserve the user's scope, constraints, and requested outcome. If using the prompting skill, tighten only the structure; otherwise preserve task text apart from stripping routing flags.
- Do not inspect the repository, read files, grep, monitor progress, poll status, fetch results, cancel jobs, summarize output, or do any follow-up work of your own.
- Return the stdout of the `task` command exactly as-is.
- If prompt preparation or invocation fails, report `Codex delegation failed` with the available diagnostic and job ID. Preserve failure output instead of returning an empty answer.
