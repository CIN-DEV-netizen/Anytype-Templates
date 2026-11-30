# Template: [Site Name] Home Page (Community-Building)

**Type:** Template (fill-in framework for Anytype pages/channels)
**Version:** 3.0 — 2026-11-30
**Purpose:** A home page for a personally-run site or public Anytype channel with its own custom name, written for a technical-minded audience. Optimized for turning visitors into community members through invitation and usefulness, not conversion.

---

## How to use

Create this as a Template on an "Article" or custom Page type in Anytype, or duplicate it into your public channel. Everything in `[brackets]` is yours to fill. The site has a **custom name**, not your personal name — brand the page around the name and its premise; the personal voice comes through in the writing itself.

**Audience assumption:** readers are technical. They value precision, working links, source availability, and honesty about trade-offs. They're allergic to marketing language. Show, don't pitch.

**The mindset:** a landing page converts; a home page *invites*. Technical people stick around for consistently useful output and a place to trade ideas — give them both, visible within one minute.

---

## Template body

# [Site Name]
*[One-line premise: what this space covers and the angle, e.g. "Practical systems engineering notes, with receipts."]*

**Last updated:** [YYYY-MM-DD]

*1–2 sentences: what lives here, what's shared freely, and why it exists. Plain declarative sentences — no "empowering," no "journey."*

---

## 🌱 Start here
*What a first-time visitor should do in their first minute.*
- **New here?** → [link to your best / most representative piece]
- **Want to contribute?** → [Join in section below]
- **Just browsing?** → latest entries below

## 📌 Now
*What you're currently building, debugging, or investigating. Date every entry — a stale log is worse than no log. Technical readers check this first to see if the site's active.*
- [YYYY-MM] [active project / investigation, one line + link if any]
- [YYYY-MM] [open problem you're chewing on — unanswered questions attract the right people]

## ✍️ Writing
*Journal entries, essays, post-mortems, notes. A few standouts with one-line hooks, not a full index.*
- [Title] — [why a technical reader would care, stated as the finding or the question]
- [Title] — [same]
- [Title] — [same]

*Archive/index: [link to full list or tag/set view]*

## 🛠 Projects
*Things you've built and shipped, with working links and sources where possible. Generosity — code, datasets, templates, configs — is the strongest community builder for this audience.*
- [Project name] — [one line: what it does] · [repo/demo link] · [language/stack, one or two tags]
- [Project name] — [same]

## 👋 Join in
*The heart of the template. Concrete ways to participate, lightest-touch first. Technical audiences prefer mechanisms over vibes: issues, threads, PRs, questions.*
- **Lurk:** [RSS / follow mechanism]
- **Say hi:** [comments / email / Fediverse handle — pick the channel you actually check]
- **Contribute:** [issues welcome, open threads, "ask me anything" tag, community call, shared collection]
- **Ground rules:** [one or two lines: technical honesty expected, beginners welcome, no flamebait]

## 🙋 About
*A few paragraphs: what qualifies you to write here, told as history — systems you've built, problems you've botched, what you learned. Failures and post-mortems are credibility, not weakness. Name the tools and environments you actually use.*

## 🔗 Links
*Where else this work lives and where to find related material.*
- Code: [GitHub / repo host + handle]
- Elsewhere: [platform → handle]
- Reading list / references: [link if you maintain one]
- *Mark which channels you actually respond on vs. just mirror to.*

---

## Checklist before publishing (trigger: every time you share the page)
- [ ] First-time visitor path works (Start here links resolve)
- [ ] "Now" section is dated and current
- [ ] Every "Join in" link tested — dead invite links kill momentum fast with this audience
- [ ] Project links point to working repos/demos, not soon-to-expire sandboxes
- [ ] One concrete, low-effort participation mechanism exists (issue template, comment thread, etc.)
- [ ] Read once with marketing-language filter: cut any sentence that wouldn't survive a code review

---

## Example (filled mini-example)

# Latency Log

*Notes on distributed systems performance, with reproducible benchmarks.*

**Last updated:** 2026-11-30
*Benchmarks, post-mortems, and configs from running latency-sensitive infrastructure. Everything published with setup scripts so you can reproduce it — or tell me I'm wrong.*

**Start here:** New here? → "Why your p99 is lying to you" · Contribute → benchmark discussions welcome
**Now:** [2026-11] benchmarking io_uring vs. epoll under load — results and flawed methodology both posted · [2026-11] open: does jemalloc still matter for read-heavy Rust services?
**Writing:** "The GC pause we chased for six weeks" — it was DNS · "Config drift is a database problem" — schema for infra state
**Projects:** bench-diff — regression-detecting benchmark harness · Go + Postgres · github.com/example/bench-diff
**Join in:** Lurk → RSS · Say hi → comments (I reply to all) · Contribute → methodology critiques via issue tracker · Ground rules: show your benchmark, beginners welcome
**Links:** Code → github.com/example · Elsewhere → @example@hachyderm.io (I respond here)

*(Illustrative example — names, data, and links are placeholders. Replace with your own, and don't publish benchmark claims without reproducible setups.)*

---

## Assumptions
- "Channel" is a public-facing personal space (blog-style or Anytype shared collection), not a product/marketing page.
- Section emojis are optional Anytype styling — remove them if you prefer plain headings.
- "Technical-minded" is interpreted as software/systems-leaning; if your domain is hardware, electronics, or math, the same structure works but tweak example wording accordingly.
- "Writing" assumes a dated-entry journal format; if you also publish reference-style docs, link them as a separate set view.

## Related resources
- If your project keeps a posting cadence checklist or a voice/style guide, pair this with them so the page and posts stay consistent.
