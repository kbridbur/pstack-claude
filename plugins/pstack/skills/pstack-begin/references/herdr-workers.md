# Delegate pstack work in Herdr

Use this procedure when a pstack workflow calls for a worker and the parent is Codex or Claude Code running in Herdr. Test the shell environment before calling Herdr.

```sh
test "${HERDR_ENV:-}" = 1
```

If the test fails, use the parent runtime's native agent tools. If it passes, read `herdr --skill` for the installed version's control rules. Use the caller's session and pane.

## Start a worker

1. Choose a unique live name that starts with a lowercase letter. Use lowercase letters, digits, hyphens, or underscores, up to 32 characters. Default to the parent's runtime kind, `codex` or `claude`. This chooses the coding agent, not its model. Use the other kind when the operator asks for it.
2. Set `worker_dir` to the reader's checkout. For a writer, create a separate checkout from the intended base with `git worktree add -b "$branch" "$worker_dir" "$base_sha"` and verify its `HEAD`. Give each non-Git writer a separate output directory. If a review needs a pinned snapshot, use the checkout the workflow prepared.
3. Inspect the caller's layout with `herdr pane layout --current`. Set `direction` to `right` for a wide pane or `down` for a narrow or tall pane. Take `pane_id` from `.result.pane.pane_id` in the split response.

   ```sh
   herdr pane split --current --direction "$direction" --cwd "$worker_dir" --no-focus
   ```

4. Resolve the workflow's role and panel seat before launching. Apply its `pstack-models.md` override, skill default, model-family rule, and effort adjustment for the worker's runtime. On Codex, use the Codex model mapping rather than a Claude model alias. An arena runner, cross-judge, or reviewer keeps its assigned seat; the parent runtime never replaces that choice.

   A new Herdr worker is a fresh CLI session. For `auto` or `inherit-parent`, resolve the parent's effective model and pass it explicitly. For `session` effort, resolve the parent's current effort and pass it explicitly. Leaving either flag out would select the new session's default, which can differ from the parent. If the effective value is unavailable, get a concrete value before launch. Use the Codex session-effort helper from [the Codex mapping](codex-tools.md) when applicable.

   When the operator chooses a different runtime, resolve the same role against [that runtime's sheet](../../setup-pstack/references/runtimes.md) and model catalog. Do not pass a Codex model ID to Claude Code or a Claude model alias to Codex. If the target runtime has no valid model for the role, get an explicit target model before launch. Preserve panel diversity and report any seat whose intended model family cannot be used. Launch once with the matching command, omitting only options that the workflow leaves unspecified.

   ```sh
   herdr agent start "$name" --kind codex --pane "$pane_id" -- \
       --model "$model" -c "model_reasoning_effort=$effort"
   herdr agent start "$name" --kind claude --pane "$pane_id" -- \
       --model "$model" --effort "$effort" --agent "$agent_type"
   ```

   On Claude Code, use `--agent` for a registered role such as `pstack:poteto-agent`. Omit it for general-purpose work or when the worker lacks the named plugin agent. In a skills-only install or on Codex, put the role in the brief. Have a poteto worker read [pstack-begin](../SKILL.md) in full. Give the comment reviewer the [comment-sicko instructions](agents/comment-sicko.md). Give the two thermos reviewers the [correctness](../../review-correctness-and-security/SKILL.md) and [maintainability](../../review-maintainability/SKILL.md) skills, respectively.

5. Keep the name, pane ID, runtime kind, worktree path, and task brief in the current task context. Herdr owns live identity and state. Use `herdr agent list` and `herdr agent get "$name"` to confirm the pane and runtime for the worker you intend to control. If launch fails or times out, inspect the worker and pane before retrying.

Each worker starts a fresh interactive session. Start the brief with `Read <absolute-pstack-begin-dir>/worker.md before anything else.` Include the goal, task, absolute work directory, and relevant file pointers. Apply any blinding rules in the workflow to the worker name, paths, and brief. Tell readers to leave files unchanged. If the task requires enforced read-only access, use an available runtime restriction such as Codex's `--sandbox read-only`, or report that enforcement is unavailable.

## Prompt, wait, steer, and stop

- Submit the brief as one quoted argument with `herdr agent prompt "$name" "$brief" --wait --timeout 60000`. For parallel work, let a separate bounded call run concurrently for each worker. A wait observes the worker settling. Read its reply with `herdr agent read "$name" --source recent-unwrapped --lines 120`. Check the reply and artifacts against the brief.
- On `blocked`, `unknown`, timeout, or a stalled prompt, inspect `agent get` and `agent read`. Confirm that the expected agent is in the foreground before sending input. Bring approval or question dialogs to the operator. A timeout bounds the wait. The worker may still be running. Continue observing with `herdr agent wait "$name" --timeout 60000` as needed. Retry submission only when you confirm the first prompt never landed. If a larger read cannot recover the reply, ask the worker to save it to a temporary file and return the path.
- To steer a worker, wait for an interactive prompt and submit the follow-up as plain prose through `agent prompt`. To change direction immediately, interrupt the turn and confirm it ended first. An active turn can satisfy a wait before a queued follow-up runs.
- To interrupt a turn, inspect the worker and send the runtime's interrupt key with `herdr agent send-keys "$name" esc` or `herdr agent send-keys "$name" ctrl+c`. Check later status and pane output to confirm the turn ended. To retire a worker, preserve its output, confirm the pane still contains your worker or its shell, close it with `herdr pane close "$pane_id"`, and confirm the pane and agent are gone before reusing the worktree. Leave the checkout available for review.

## Smoke check

In a disposable Herdr session, start Codex and ask pstack to delegate two read-only checks in parallel, assigning one to Claude Code. Confirm that both worker panes appear, focus stays on the caller, and the parent reads both replies. Repeat from Claude Code. In a disposable Git repository, delegate a one-file edit and check that the change exists only in the worker's checkout. Outside Herdr, rerun the read-only request and confirm dispatch through native tools.
