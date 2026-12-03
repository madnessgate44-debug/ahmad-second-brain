# blind sniper

**Aliases:** Blind Sniper, blind sniper, Blind-sniper-, بلايند سنايبر

**Repo:** https://github.com/madnessgate44-debug/Blind-sniper-

**Live:** https://blind-sniper-runtime.vercel.app

**Type:** project

**Source page:** memory/entities/projects/blind-sniper.md

---

# Blind Sniper

[[ahmad]] calls it "an operating system" he is building. Intended purpose (stated 2026-11-24): a coding-agent backend living on GitHub so that any chat app he talks to from his phone (ChatGPT, Claude, Instinct…) can act like Codex / Claude Code — hand off a coding task, have the repo edited and tested, get a diff/PR back.

State per static review 2026-11-24: substantial agent runtime (model worker, tool execution, durable task queue, memory, daemon, 29 test files); model-provider path targets Gemini; live health endpoint reports worker not activated / execution disabled; checked-in status says autonomous production execution NO-GO; ChatGPT bridge incomplete; README describes the Noor app instead of the runtime. Architecture doc: `chatgpt-home/CODEX_RUNTIME_ARCHITECTURE.md`. Not yet a working end-to-end loop.

**Paused 2026-12-01** by Ahmad in favour of the multi-tool quota workflow — [[free-quota-orchestration]]. Last proven state before the pause: a ChatGPT 44 chat ran a two-file edit task end to end (538 tests, 6 min, 2026-11-30 6:33 PM); auto-repair path tested only by tests; PR #151 (tests on every PR) awaits Claude review.

Governing objective (since 2026-11-28): Ahmad's own independent Codex, controlled from his ChatGPT account through an owner-only MCP connection, not dependent on Instinct's Codex install — [[blind-sniper-independent-codex]].

**Goal as Ahmad frames it (2026-11-29 9:20 PM, voice):** Claude Code is a car; he wants his own car built like it so all repos/projects/plugins made for Claude Code (and Codex) work on it, with a swappable engine (DeepSeek or any model). Controlled from both [[chatgpt]] and [[claude]] — "all the communication will be through ChatGPT or Claude" (2026-11-30 4:07 PM); a separate dashboard or mobile console is not the point. Wants to hand it a plugin repo and have it install it — or rebuild/reverse-engineer it (2026-11-29 9:34–9:37 PM, Lemo Opuscar plugin example, useful for Amina/Noor). Free only, always-on home with no card ([[blind-sniper-over-claude-code-server]]). Approvals of tasks: automatic ("تلقايي", 2026-11-30 4:44 PM), with limits (own repo, script/test files, no auto-merge to main, 20 tasks/day) — PR #145, not merged as of 4:50 PM.

**State (Instinct reports, through 2026-11-30 ~4:50 PM):** ChatGPT (madnessgate44) → Cloudflare Worker MCP (`bs-mcp-status.madnessgate44.workers.dev/mcp`) → GitHub Actions executor; Gemini writes code (free tier; second key from madnessgate40 stored, auto-failover being built). Confirmed 2026-11-30 4:40 PM: a code task from ChatGPT edited two files, tests passed, draft PR #144, result returned to the ChatGPT chat. Merged: M2–M5 (2026-11-29), project-and-skill loader (reads Claude Code plugins/skills and imported instructions, doesn't run them). Executor integration test green on GitHub runners (525 repo tests). Engine-swap layer on a test branch (simulated). Open models on free runners: 7B fixed toy bugs but failed a real repo; 14B fixed a real idna bug once (~25 min per run). Claude side: Ahmad put the Blind Sniper MCP in his free Claude's only custom-connector slot (replacing the GitHub connector, 2026-11-29 ~9:08 PM); control from Claude not yet proven. Audit (2026-11-29 9:25 PM): two separate systems — live Worker path and a separate Python runtime — to be merged on the working path; still missing an interactive Claude-Code-like session, running plugins/skills, a strong free model. Status page `bs-status.madnessgate44.workers.dev` (Ahmad called it irrelevant). Hosting limits: Cloudflare free 100k requests/day, 10 ms CPU; GitHub public-repo runners 4 CPU / 16 GB / 14 GB, 6 h per job.

**Repo identity:** `Blind-sniper-` also holds an old Miss Noor live preview, added 2026-10-25 by a commit authored "openhands" (pre-Noor content archived at tag `archive/pre-miss-noor-2026-10-25`); its README described Noor, which misled [[claude]]. With Ahmad's "Approved, proceed." (2026-11-29 1:39 PM) Instinct fixed only the README (PR #117), keeping repo name, code and Noor preview; then executed Ahmad's 3-PR prompt: README replacement (#118), Claude home (#119), Codespaces config (#120). Ahmad was angry at the apparent repo/organization changes ("why are you f****** with my repos", 1:37 PM).

Earlier target (stated 2026-11-26 5:55–5:57 AM): Blind Sniper should be "a copy of" Instinct — its own accounts, OAuth grants and connectors (not Instinct's), memory and task tracking — so Ahmad can talk to it through [[chatgpt]] like he talks to Instinct. Instinct may add whatever connectors/capabilities it needs. As of 2026-11-26/27 [[codex]] writes code for it, with Instinct reviewing; runtime fixes (false-success prevention, permission checks, recovery, task intake) merged to main and deployed; read-only GitHub connector and filesystem/terminal connector in draft PRs. Not yet a usable coding product (Instinct, 2026-11-27). Current review/planning with ChatGPT on GitHub: [[ai-reviewer-coordination]]. Being fixed as part of [[coding-tools-os]] (with [[forge]], Watcher, OpenHands; [[reverse-engineer-everything]] builds run in this repo's Actions); Ahmad also wants browsing abilities. Part of [[app-portfolio-to-sellable]].
