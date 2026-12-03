# blind sniper over claude code server

**Aliases:** rent a server for Claude Code, keep building Blind Sniper, Blind Sniper hosting, always-on home

**Type:** decision

**Source page:** memory/knowledge/decisions/blind-sniper-over-claude-code-server.md

---

# Keep building Blind Sniper instead of renting a server for Claude Code

**Source:** WhatsApp voice notes, 2026-11-30 2:27–3:19 PM (Egyptian Arabic).

**Context:** A friend of [[ahmad]] has hosting space and asked how much storage Blind Sniper needs (2:29 PM). Instinct's sizing (checked against the code, 2:31 PM): control/state/tasks only — 1 CPU, 2 GB RAM, 10 GB disk, key-based SSH, no open ports; 20 GB if tests run on the host, 30 GB with Docker; a local model needs 8–16 GB RAM and 20–30 GB. Ahmad thought 40 GB was far too much ("كنت فاكر هتبقى جيجا"). A paid VPS (~$5/month) is "كتير جدا عليا" — he doesn't want to pay, only wanted the price.

**Options weighed (3:18 PM):** rent a server and just install Claude Code "like any normal human", or keep building [[blind-sniper]] — whose point is being free and phone-driven. Instinct reported Claude Code needs a paid Pro plan or paid API.

**Decision (3:19 PM):** "خلينا نديها بليند سنايبر يبقى احسن من كلود كود" — continue with Blind Sniper, aiming to make it better than Claude Code. Always-on home must be free with no card or payment (stated 1:15 PM); current always-on part is the Cloudflare free Worker, heavy execution on free GitHub runners. The friend's host remains a possible free option.
