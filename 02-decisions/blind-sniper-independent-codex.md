# blind sniper independent codex

**Aliases:** Blind Sniper governing objective, Blind Sniper is the Codex, independent Codex runtime, owner-only ChatGPT connection

**Type:** decision

**Source page:** memory/knowledge/decisions/blind-sniper-independent-codex.md

---

# Blind Sniper is Ahmad's own independent Codex, controlled from ChatGPT

**Source:** [[ahmad]] pasted [[chatgpt]]'s statement into WhatsApp on 2026-11-28 1:38 PM ("This is what ChatGPT told me about Blind Sniper now"), then pasted ChatGPT's "PROMPT TO INSTINCT — BLIND SNIPER OWNER-ONLY CHATGPT CONNECTION" at 2:02 PM and, when Instinct called it a brief to evaluate, corrected: "This is not a brief to evaluate. This is a prompt to execute." (2:02:53 PM). The wording is ChatGPT's; Ahmad adopted it by forwarding and ordering execution.

**Decision:** [[blind-sniper]] is the target product — a complete, independent coding environment ("the Codex we are building") that Ahmad operates through ChatGPT and GitHub. It must not depend on Instinct's [[codex]] installation; Instinct is an implementation contributor, not owner of the architecture. Shifts away from the 2026-11-27 framing of Codex + Blind Sniper as two systems with Codex as Blind Sniper's first coding backend ([[coding-tools-os]]).

**Architecture:** ChatGPT = interface, intelligence, engineering direction → authenticated control API / MCP → Blind Sniper runtime (orchestration, independent planner/architect/coder/reviewer/tester/security agents, execution, native browser, persistence, governance) → GitHub + execution environment. Model provider supplies intelligence only.

**Connection brief requirements:** public HTTPS MCP endpoint; OAuth or other supported auth; owner-only authorization; persistence across restarts and ChatGPT sessions; real (not mocked) initial tools — status, list/inspect repos, read file, search code, list issues/PRs, create task, dispatch agent, task status/result, run tests, request approval; setup doable from the ChatGPT Android app without terminal/IDE; no credentials in chat or GitHub; GitHub + Vercel preferred hosting, no paid infra without approval; follow `ENGINEERING_EXECUTION_OS.md v2.3` (inspect → specify → plan → execute → deploy → verify → close). Does not override PR #91's acceptance gate or current ticket scope.

**Ahmad's restatement (2026-11-29, WhatsApp voice):** "Blind Sniper should be as codex that I can run through ChatGPT that lives on GitHub. It should be exactly as codex… It's in the documentation" (1:01 PM); code repair inside a ChatGPT chat is not Codex — "Codex is very different" (12:58 PM). ChatGPT must be able to approve and finish work itself, with the same permissions Instinct has, built into the code — needing his approval link is a design failure (11:04–11:05 AM). "Always get back to the main goal which Blind Sniper should be my own codex" (1:08 PM). Account: "I will dedicate the ChatGPT Magnus Gate 44 to Blind Sniper" (1:08 PM) — so Blind Sniper's ChatGPT side is the madnessgate44 account, not madnessgate40 (Noor apps later also connected to ChatGPT 44, 5:39 PM). He said this is taking a lot of his time. Widened 2026-11-29 evening: controllable from both ChatGPT and [[claude]], Claude-Code-compatible with a swappable model engine — see [[blind-sniper]].

**Definition of complete:** Ahmad opens his ChatGPT account, invokes a Blind Sniper tool, has it inspect a real repo, dispatches a real task, and gets the result back in the same ChatGPT conversation; work survives interruptions. Read-only access is "the foundation, not the finished product" (ChatGPT text he pasted 3:08 PM).
