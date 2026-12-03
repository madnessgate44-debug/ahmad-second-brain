# forge

**Aliases:** Forge, فورج, Firstborn

**Repo:** https://github.com/madnessgate44-debug/Firstborn

**Type:** tool

**Source page:** memory/entities/tools/forge.md

---

# Forge (repo `Firstborn`)

One of [[ahmad]]'s half-built coding agents; code lives in the `Firstborn` repo on [[madnessgate44-debug]], which also holds design-tool config (`design/penpot-loop`). Ahmad wants it fixed so Instinct can actually use it for coding work — part of [[coding-tools-os]].

Observed state (Instinct reports, 2026-11-24/25): several fixes merged to main (failure diagnostics, saving work / blocking out-of-scope changes, truncated large replies saved as partial, larger files, lockfile not rewritten by checks). A small README task succeeded end-to-end on a free GitHub runner with a local model (2026-11-25). On 2026-11-26 Instinct found the earlier "success" was only a README line edit; Forge then completed its first real coding task (a function + tests, 9 independent tests passed) and it was merged that evening. Branch push hit read-only GitHub permissions; large multi-step tasks not yet proven. Instinct's recommendation (2026-11-26): keep Forge as an independent alternative to [[codex]]. A test sandbox repo `forge-qualification-sandbox` exists. [[blind-sniper]] can independently verify Forge output (bridge built, PR #151).
