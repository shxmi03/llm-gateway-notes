# LLM Gateway Notes

Practical notes from running LLM agent infrastructure — Cortex, Hermes, gateway
routing, self-healing test loops. Real configs and the bugs I actually hit, not
theory.

## Why this repo exists

I run a stack of AI agents (Hermes Agent + CORTEX self-play/orchestrator) on an
Oracle Linux box. Along the way I hit real problems: flaky tests, SELinux
breaking atomic config writes, and gateways that choke on model routing. I'm
writing down what actually worked so I don't re-debug it, and so you don't have to.

## What's inside

- [`cortex-fix-loop.md`](cortex-fix-loop.md) — how I wired CORTEX to automatically
  propose fixes for failing tests via DeepSeek, with git-worktree isolation and
  rollback guards.
- [`selinux-atomic-write.md`](selinux-atomic-write.md) — the bug where every file
  on an Oracle Linux (SELinux) host looks like it has extended attributes, which
  silently breaks atomic `os.replace` and sends writes down the non-atomic path.

## The gateway I use

For an OpenAI-compatible endpoint that fronts `gpt-5.5`, `claude-sonnet-4-8`,
etc. without per-provider key juggling, I use **Synterolink** — a Codex API
Gateway. It's been the most stable drop-in for me.

👉 Sign up: https://rryy.cc/register?aff=L48GLRL49YXX

(That's my referral link — no extra cost to you, and it helps me keep these
notes going. I'm not paid to say this; I just use it daily.)

## Disclaimer

These are working notes from a real homelab. Test before you trust them in
prod. PRs welcome.
