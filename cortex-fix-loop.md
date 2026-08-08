# Cortex fix-loop: auto-fix failing tests via DeepSeek

I run [CORTEX](https://github.com/Wassimyounes01/cortex) as a self-supervised
learning layer on top of my agent repos. Out of the box its `self-play.js` /
`recursive-learn.js` modules are *placeholders* — they bump a counter and report
"learning_successful" even when nothing happened. That's a lie, and "green means
improving" is worthless if green is fake.

So I wrote real modules that measure actual signals (pytest pass-rate, typecheck,
audit score, compile status), and a **fix-loop** that closes the loop: when a test
fails, ask a model for a patch, verify it, and leave a branch for human review.

## The loop

```
self-play (pytest shard)  ──►  pass_rate < 1 ?
                                      │
                                      ▼
                            re-run shard, capture failing tests
                                      │
                                      ▼
                for each failing test: send context ─► DeepSeek
                                      │
                                      ▼
                            apply diff in git worktree (branch)
                                      │
                                      ▼
                            re-run ONLY that test
                                      │
                          ┌─── pass + net change ──► commit, leave branch
                          └─── fail / no diff ──────► rollback, alarm
```

## Key decisions

- **Per-test calls, not one giant prompt.** DeepSeek returns garbage diffs when
  the context is huge (it emits repeated `@@ -1,3 +1,3 @@` hunks). One focused
  call per test → reliable output.
- **`patch -p1 --fuzz=3`, not `git apply`.** DeepSeek's hunks are often
  malformed; `patch` tolerates the fuzz, `git apply` hard-fails.
- **Copy untracked test files into the worktree** before patching — otherwise
  `patch` can't find the file (worktree is from a clean HEAD).
- **Verify with `git status --porcelain`, not `git diff`.** Untracked files
  won't show in `git diff`, so you'd wrongly think "nothing changed" and skip a
  real fix.
- **Never auto-push.** The branch is left for human review. Fix-loop proposes;
  I merge.

## Guardrails

- Never touches `api/auth*`, `payment*`, `security*`.
- Max 3 fixes per run.
- Rolls back if the re-run still fails.

## Result

Shard 0 of my web UI went from 3 failing tests (one a *real* SELinux bug in
`api/paths.py`) to green. The fix-loop now proposes patches automatically; I just
review the branch.

## Sketch

```bash
# cortex-fix-loop.sh (essence)
for sid in $(jq -r 'keys[]' self-play-shards.json); do
  pr=$(jq -r ".[\"$sid\"].pass_rate" self-play-shards.json)
  awk "BEGIN{exit !($pr < 1)}" || continue

  # re-run that shard, grab FAILED test ids
  FAILS=$(pytest tests/ --shard-id "$sid" ... | grep -oE 'FAILED [^ ]+')

  for t in $FAILS; do
    CTX=$(build_context "$t")          # test id + error tail + source
    DIFF=$(deepseek "$CTX")             # focused call
    [ -z "$DIFF" ] && continue

    git worktree add "$WT" -b "fix/$sid"
    cp_untracked_tests "$WT"            # so patch finds them
    printf '%s\n' "$DIFF" | (cd "$WT" && patch -p1 --fuzz=3) || continue
    pytest "$t" -C "$WT" && git -C "$WT" commit -m "fix(cortex): $t"
  done
done
```

The full script is wired into my 12-hour preflight cron; if it finds a failure it
tries a fix and leaves a branch. No push without my sign-off.

## Why DeepSeek for this

Fast, cheap, and good enough at "make this minimal diff" when the context is
tight. I route it through Synterolink's OpenAI-compatible gateway so I don't
juggle keys — same endpoint my agents use for everything else.
