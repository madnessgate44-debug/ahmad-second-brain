# codex

**Aliases:** Codex, Codex CLI, كودكس, كوديكس, Kodex, "Codex system", "كودكس النظام"

**Type:** tool

**Source page:** memory/entities/tools/codex.md

---

# Codex (OpenAI Codex CLI, run on Ahmad's account)

OpenAI's coding agent CLI. [[ahmad]] wants it as the main coding executor and, together with [[blind-sniper]], turned into "a complete software company" that builds his apps; [[chatgpt]] should be able to access and work with it directly. Goal and state: [[coding-tools-os]].

- **Account:** signed in through the ChatGPT account on madnessgate44@gmail.com ("Continue with Google", Free plan) that Instinct created 2026-11-26 at Ahmad's request — no paid plan. Details: [[account-access]].
- **Home:** Google Cloud Shell on madnessgate44@gmail.com (https://shell.cloud.google.com), start command `bash ~/codex-host/start.sh`; setup files in `~/codex-host`, Blind Sniper checkout in `~/repos`, work/checkpoints in `~/work` (Instinct report 2026-11-27 ~9 AM). Survives Cloud Shell restarts and reinstalls itself from the official source; Cloud Shell sleeps when idle and has a ~50 h/week quota, so it is not an always-on server. Why this host: [[codex-hosting-search]].
- The first Codex runs (2026-11-26 afternoon) were on Instinct's temporary cloud computer and did not persist — Ahmad was angry he'd been led to think it was permanent ("Then there is no codex", 2026-11-26 9:49 PM).
- **Equipment (Instinct reports):** version 0.172.0; no MCP connectors, no custom agents as of 2026-11-26 9 PM; one added skill `bs-review-gate` (makes it run and report tests). By 2026-11-27 1:33 PM: a coding skill, task runner and restore steps, three acceptance tests passing. Cloud Shell lacked GitHub CLI auth (2026-11-27).
- Work done: Blind Sniper parser tests, recovery/task-completion logic, task-intake (PR #91) — merged into Blind Sniper.
- ChatGPT → Codex direct control: not working yet (2026-11-27); a free ChatGPT custom-tool call succeeded as a route test.
