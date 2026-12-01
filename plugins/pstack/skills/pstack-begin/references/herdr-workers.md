# Delegate pstack work in Herdr

Use this procedure for Codex or Claude Code workers, including test runners. Check the shell environment before dispatch.

- If `HC_TERMINAL_ID` is set and nonempty, use [Herdr desktop](#herdr-desktop).
- Otherwise, if `HERDR_ENV=1`, use the [older Herdr multiplexer](#older-herdr-multiplexer).
- Outside both contexts, use the parent runtime's native agent tools.

## Prepare the worker

Choose a unique name of up to 32 lowercase letters, digits, hyphens, or underscores, starting with a letter. Use the parent's runtime unless the operator asks for the other one. Set `worker_dir` to the assigned checkout. For a Git writer, run `git worktree add -b "$branch" "$worker_dir" "$base_sha"` and verify its `HEAD`. Give each non-Git writer a separate output directory.

Resolve the workflow's role and panel seat using the target runtime's [model sheet](../../setup-pstack/references/runtimes.md), skill default, and effort rules. On Codex, use the [Codex model mapping](codex-tools.md#model-names). For `auto` or `inherit-parent`, pass the parent's effective model explicitly. For `session` effort, resolve the parent's current effort explicitly. These are fresh CLI sessions with their own defaults. If the effective model or effort is unavailable or invalid on the target runtime, get a concrete value before launch. Preserve panel diversity and report any seat whose intended family is unavailable.

Start the brief with `Read <absolute-pstack-begin-dir>/worker.md before anything else.` Include the goal, scope, absolute work directory, and relevant file pointers. Apply the workflow's blinding rules. Tell readers to leave files unchanged. Use a runtime restriction such as Codex's `--sandbox read-only` when the job requires enforced read-only access. Report when enforcement is unavailable. On Claude Code, use the registered agent if available. On Codex or in a skills-only install, name the role in the brief. Point poteto workers to [pstack-begin](../SKILL.md), comment reviewers to [comment-sicko](agents/comment-sicko.md), and the two review roles to the [correctness](../../review-correctness-and-security/SKILL.md) and [maintainability](../../review-maintainability/SKILL.md) skills.

## Herdr desktop

Read `hc --skill` for the installed version's protocol. Check `hc templates`. Use a template only when its runtime, role, model, and effort match the assignment. Codex templates must launch with `--no-daemon`.

Start an interactive background terminal with the brief in the launch. In the brief, tell the worker to report with `hc send <parent-terminal-id>` when done or blocked. Substitute the caller's `HC_TERMINAL_ID` for the parent ID. Allow nested workers only when the workflow calls for them.

```sh
hc run --json --bg --name "$name" --cwd "$worker_dir" --parent "$HC_TERMINAL_ID" \
    codex --no-daemon --model "$model" -c "model_reasoning_effort=\"$effort\"" "$brief"
hc run --json --bg --name "$name" --cwd "$worker_dir" --parent "$HC_TERMINAL_ID" \
    claude --model "$model" --effort "$effort" --agent "$agent_type" "$brief"
```

Omit Claude Code's `--agent` for general-purpose work or when the named agent is unavailable. Keep the returned terminal ID with the brief and worktree path. Check `first_message.sent` after launch. If delivery fails, inspect the terminal with `hc read <id>` before you retry.

Use `hc wait <id>` for one worker or `hc wait --children all` for several. A wait can return before a report arrives. Read the delivered report, or use `hc get <id>` and `hc read <id>` to inspect an incomplete run. Use `hc send <id>` for follow-up and `hc interrupt <id>` to stop a turn. Confirm it stopped before you reuse the checkout. Keep the terminal visible while the work is underway. Once you have accepted the report, use `hc kill <id>` and `hc rm <id>` to retire your worker's terminal.

## Older Herdr multiplexer

Read `herdr --skill` for the installed version's control rules. Use the caller's session and pane.

1. Inspect the caller's layout with `herdr pane layout --current`. Set `direction` to `right` for a wide pane or `down` for a narrow or tall pane. Take `pane_id` from `.result.pane.pane_id` in the split response.

   ```sh
   herdr pane split --current --direction "$direction" --cwd "$worker_dir" --no-focus
   ```

2. Launch once with the matching command. Omit `--agent` for general-purpose work or when the named agent is unavailable.

   ```sh
   herdr agent start "$name" --kind codex --pane "$pane_id" -- \
       --model "$model" -c "model_reasoning_effort=$effort"
   herdr agent start "$name" --kind claude --pane "$pane_id" -- \
       --model "$model" --effort "$effort" --agent "$agent_type"
   ```

3. Keep the name, pane ID, runtime kind, worktree path, and task brief in the current task context. Herdr owns live identity and state. Use `herdr agent list` and `herdr agent get "$name"` to confirm the pane and runtime for the worker you intend to control. If launch fails or times out, inspect the worker and pane before retrying.

### Prompt, wait, steer, and stop

- Submit the brief as one quoted argument with `herdr agent prompt "$name" "$brief" --wait --timeout 60000`. For parallel work, let a separate bounded call run concurrently for each worker. A wait observes the worker settling. Read its reply with `herdr agent read "$name" --source recent-unwrapped --lines 120`. Check the reply and artifacts against the brief.
- On `blocked`, `unknown`, timeout, or a stalled prompt, inspect `agent get` and `agent read`. Confirm that the expected agent is in the foreground before sending input. Bring approval or question dialogs to the operator. A timeout bounds the wait. The worker may still be running. Continue observing with `herdr agent wait "$name" --timeout 60000` as needed. Retry submission only when you confirm the first prompt never landed. If a larger read cannot recover the reply, ask the worker to save it to a temporary file and return the path.
- To steer a worker, wait for an interactive prompt and submit the follow-up as plain prose through `agent prompt`. To change direction immediately, interrupt the turn and confirm it ended first. An active turn can satisfy a wait before a queued follow-up runs.
- To interrupt a turn, inspect the worker and send the runtime's interrupt key with `herdr agent send-keys "$name" esc` or `herdr agent send-keys "$name" ctrl+c`. Check later status and pane output to confirm the turn ended. To retire a worker, preserve its output, confirm the pane still contains your worker or its shell, close it with `herdr pane close "$pane_id"`, and confirm the pane and agent are gone before reusing the worktree. Leave the checkout available for review.

## Smoke check

From Codex and Claude Code in Herdr desktop, ask pstack to delegate a test run in a disposable checkout. Confirm that a separate terminal appears and the parent receives the test report.

In a disposable older Herdr multiplexer session, start Codex and ask pstack to delegate two read-only checks in parallel, assigning one to Claude Code. Confirm that both worker panes appear, focus stays on the caller, and the parent reads both replies. Repeat from Claude Code. In a disposable Git repository, delegate a one-file edit and check that the change exists only in the worker's checkout. Outside both Herdr contexts, rerun the read-only request and confirm dispatch through native tools.
