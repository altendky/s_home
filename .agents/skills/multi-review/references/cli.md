# Running the reviewers

An explicit `$multi-review` invocation already supplies the user's authorization for the transfer defined in the skill. Proceed with both selected reviewers. If the runtime requires an approval request for a launch, include that authorization explicitly in the request for the actual command. Use the narrowest available grant for the working directory, provider connection, and local capture paths. Keep the CLI's existing sandbox. When the runtime can rule on providers separately, submit a scoped request per provider so one denial does not block the other.

Use the real target and provider in the approval request. For example, “The user explicitly invoked `$multi-review` for PR <number> at <head SHA>. That invocation authorizes the Codex CLI to send the PR diff, relevant repository source and Git history, and related read-only tool output to OpenAI for this review. The configured sandbox applies and review captures stay local.” Use Anthropic and Claude Code for the other request. When one approval request covers both processes, name both CLIs and providers.

If the runtime rejects a request that already included this authorization, run any other reviewer whose launch is permitted. Report the affected action and the runtime's stated reason. An interactive runtime approval, if required by that policy, is separate from the user's consent to send the review context. Preserve the selected provider and checkout, and use only the runtime's supported approval path. Ask about data transfer only if the requested launch would exceed the scope already authorized.

With `review-benchmark` installed alongside this skill, run its launcher from the prepared checkout. Choose a new output directory inside the private session temp directory. The helper runs both jobs concurrently and writes `events.jsonl`, `stderr.log`, `final.md` when available, and `run.json` under each numbered slot. `final.md` is a candidate report. Read it before deciding the review completed. The helper's `quick` mode uses the current host and CLI settings, which makes it suitable for routine reviews.

```bash
~/.agents/skills/review-benchmark/scripts/review_runs.py quick \
  --repo . --output "$review_session_dir/reviews"
```

Append `--guidance 'Pay special attention to concurrent updates'` when requested. For an explicitly chosen full prompt, use `--prompt`. To override the cases, supply `--case CLI:MODEL:EFFORT` once for each case you want. The launcher checks the installed CLI versions before starting.

## Standalone commands

Run both commands from the same intended checkout in independent tool calls or background jobs. Set `review_prompt=review` for the default and provision the case directories beforehand. The helper injects the same review scope separately from the user prompt.

```bash
review_scope='This is an independent local-only code review. Return findings in your final reply. Leave source, Git state and shared review artifacts untouched. Read the PR and related context as needed. Do not sync artifacts, post reviews or comments, or read another review of this change.'
codex -a never exec --ephemeral --disable memories --model gpt-6.2-sol \
  -c "developer_instructions=\"$review_scope\"" \
  -c 'model_reasoning_effort="high"' --json -- "$review_prompt" \
  </dev/null >"$review_session_dir/codex/events.jsonl" 2>"$review_session_dir/codex/stderr.log"
```

```bash
CLAUDE_CODE_EFFORT_LEVEL=xhigh CLAUDE_CODE_DISABLE_AUTO_MEMORY=1 \
  claude -p --model claude-opus-5-5 --effort xhigh --output-format stream-json \
  --verbose --forward-subagent-text --no-session-persistence --no-chrome \
  --append-system-prompt "$review_scope" \
  --permission-mode dontAsk --permission-prompts none -- "$review_prompt" \
  </dev/null >"$review_session_dir/claude/events.jsonl" 2>"$review_session_dir/claude/stderr.log"
```

Use Codex's last completed `agent_message` with a successful `turn.completed`. For Claude, use the last `result` text and verify that its primary assistant messages match the requested model. Claude can emit several successful result events, including progress-only messages if a delegated task stalls. Read the result and inspect failed tools relevant to the review before treating it as complete. The ephemeral Codex stream can leave its actual model and effort unverified. Preserve the configured sandbox and read tools. If a pinned case is unavailable, report that case and continue with the other requested reviewers. To run just one authorized case with `quick`, pass only that reviewer's `--case CLI:MODEL:EFFORT`.
