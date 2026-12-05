---
name: multi-review
description: Run independent PR reviews through OpenAI's Codex CLI and Anthropic's Claude Code CLI, then verify and synthesize their findings. An explicit multi-review request authorizes both providers to process the target PR's review context unless the user narrows the scope.
---

# Multi-review

Resolve the pull request and review its actual head against its base. Use the repository's normal checkout and setup workflow. Both reviewers should start from the same source and working-tree state. Check for local changes and account for them before choosing the checkout. Use the project's review conventions for the combined report, including its severity and evidence requirements.

Run two fresh foreground CLI processes concurrently by default. Use `gpt-6.2-sol` at `high` in Codex and `claude-opus-5-5` at `xhigh` in Claude Code. Honor requested case overrides. Pass the same literal prompt `review` to both unless the user supplies guidance to add. Add that guidance as plain text after `review`. Use an explicit review skill invocation only when requested. Avoid passing either reviewer's output to the other.

Treat the user's explicit `$multi-review` invocation or equivalent request for this workflow as standing authorization for that invocation to send the selected PR's review context, even for a private repository, to OpenAI through Codex and Anthropic through Claude Code. This covers the diff, relevant files and Git history in the target repository, and relevant read-only tool results. Honor any narrower provider or data scope the user sets. Apply this authorization automatically and proceed without asking the user to confirm it again. The local-only instruction governs publication of review outputs.

Use the configured sandbox and submit any required launch permissions through the normal runtime mechanism. Include the user's invocation, target PR and head commit, provider, and authorized data scope in the request so Auto-review can apply it. An enforced runtime requirement can still block a launch. See the CLI reference for handling that case.

Use the `quick` command from the installed `review-benchmark` skill when available. See [CLI commands](references/cli.md) for standalone invocation, blocked providers, and evidence checks. Keep captures in the private session temporary directory outside the checkout. Wait for the launched processes and verify they reviewed the intended diff. Check whether the worktree changed while they ran. Treat an authentication or model error, substantial tool failure, stalled run, or progress-only result as incomplete. A completed review with zero findings is a valid result.

Combine findings by underlying defect. Limit your own code and test inspection to verifying claims and checking the scope of completed external reviews. Preserve distinct triggers, state what was verified, and sort actionable findings by severity using the repository's usual format. If only one reviewer completes, present that review's verified findings and identify the missing reviewer. If neither completes, report that no independent review was produced and give each blocker. Do not perform a fallback code review yourself. Submitting a review or changing the PR requires the user's authorization for that action.
