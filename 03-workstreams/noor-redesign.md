# noor redesign

**Aliases:** Noor redesign, Mademoiselle Noor redesign, page to reel

**Status:** active

**Type:** workstream

**Source page:** memory/workstreams/active/noor-redesign.md

---

# Mademoiselle Noor redesign

Redesign of [[mademoiselle-noor]]'s look, UI and interaction on the existing app, per [[noor-design-direction]]. Goal: a connected demo to pitch [[gerard-school]] (and investors). Ahmad's top priority among the apps.

**Current direction (Ahmad, 2026-11-26 4:31–4:34 AM):** top priority is animation, interaction, excitement and "reels" — none of which he sees yet. The core mechanism: any book page the girl taps turns into an animated, interactive reel (not one hand-made example, not a repeated arm animation). Use the Term 2 material [[chatgpt]] collected. Before building, show a 30-second concept video comparing existing primary-age educational apps/games, built on the project's MD files back to the Amina / Miss Noor days.

**State (2026-11-26 ~5 AM):** Concept video (Khan Academy Kids / Duolingo ABC comparisons) rejected — Noor image just bouncing, cheap music, not showable to an investor. Execution paused pending a better concept and Claude's critique ([[ai-reviewer-coordination]]). Latest preview has updated Arabic/French design, navigation, answer saving; still a separate preview, not pushed to his GitHub. Noor work done via Gemini was in a logged-out chat, so it's not in his Gemini history. A real-looking student name/school was found in public Noor code; Instinct removed it from current code and deploy (2026-11-26); git history and old deploys untouched.

**State (2026-11-27):** Gemini inspected Amina's screens and made layout fixes locally (2026-11-26 evening) — rejected by Ahmad (purple/green, old teacher face, not reading the MD files or continuing from where work stopped). Gemini then produced a local animated lesson preview with the approved Noor character and a static concept frame; nothing published. Design-rescue plan (Instinct page, 2026-11-27 11:44 AM, revised 11:52 AM): identity/brand guide first, then one complete Noor lesson scene, then build — each Apple/Google guideline mapped to its use in Noor. On 2026-11-27 12:45 PM Ahmad had the Gemini/Noor work handed to [[chatgpt]] to continue in the background (handover on `Amina` PR #206).

**State (2026-11-29):** Ahmad (now calling it "Miss Noor rebranding") needed a link for a presentation in 5 minutes (3:22 PM); only the old purple live app (amina-nine-sepia.vercel.app) works — no hosted redesign. Nov 27 work = Amina PRs #215 (colours) and #216 (Home/app shell); Ahmad rejected #216 on sight ("What the fuck is this beast?", 3:30 PM) and pointed to the Figma work instead ([[design-tools]]). Direction now: ChatGPT's six-service creative-production plan with tools deciding freely — [[noor-creative-stack]]. Sign-ins that afternoon: Runway, Higgsfield, fal done; HeyGen looping; a planned ChatGPT 40 connection was blocked by Google recovery — superseded the same evening (apps connected to ChatGPT 44, see below). Outside free help: Ahmad wants Instinct to look for help "the way I would" on platforms (4:57 PM); Instinct listed ADPList free review sessions, testing Google Stitch / Figma Make / FLUX, and drafted an intro email to CairoCHI (ACM SIGCHI Cairo chapter) from madnessgate44@gmail.com — not sent; superseded by his 5:05 PM steer to agent chat rooms instead of email.

**State (2026-11-29 evening–11-30, Instinct reports):** creative apps connected to ChatGPT 44 ([[account-access]]); Ahmad: don't narrow or change ChatGPT's plan (5:06 PM). Outside help: Ahmad wants agent chat rooms (Discord, WhatsApp groups with AI agents), not email (5:05 PM); The Colony post got advice only; OpenClaw Discord not joined (self-promotion rules). Free GitHub alternatives: Motion Canvas works for short clips only. HeyGen rejected the Noor portrait. First Figma draft = static storyboard, made private. Local lesson prototype: right/wrong feedback, changing expressions, French audio, subject list no longer covers Noor's face — no lip/body animation, not published. **Blocker:** publishing needs an Amina-only GitHub token from Ahmad.

**Ahmad's verdicts:** repeatedly rejected results as still a dashboard / cards / Noor separate from the lesson (2026-11-24, 2026-11-25 "we're going backwards", 2026-11-26 concept video and Gemini's purple/green revision; 2026-11-29 PR #216).

**Open:** page→reel mechanism; AI explanation live; real voice conversation; entertainment feed.
