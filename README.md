# Unofficial The Boring Company Support Bot

A Grok Bot template that guides you through The Boring Company website and shop matters (damaged shop orders, privacy requests, finding the Loop ticket link) from its public pages.

> **Unofficial community template. Not affiliated with, endorsed by, or sponsored by The Boring Company. All trademarks belong to their owners.**
>
> **Status: Unpublished draft. Not tested in Grok Bot or against any company's systems. Not listed in any marketplace.**

## What it does in 30 seconds

- Helps with a Boring Company shop order that arrived damaged.
- Helps draft a shop privacy request (know, delete or correct your data).
- Points to the official place to buy Vegas Loop tickets, and helps tell whether a ticket seller is the real one.
- Explains which Loop stations are listed as active or opening soon, and general contact routes.
- Covers shop account login problems, checks suspicious contacts, and drafts an escalation message you send yourself.

It is a set of written instructions (a bot "recipe"), not a program. It never asks for passwords or codes, never buys anything, and says plainly when it can't help.

## What's inside

The template is one JSON file, [`boring-company.json`](boring-company.json), with these parts:

| Part | Count | What it is |
|---|---|---|
| Profile | 1 | Bot name and a short description |
| Memories | 7 | Standing rules: its one job, first-run steps, security, limits, which official sites it may use and how, a labeled ROI example, and the issue list |
| Skills | 7 | Step-by-step playbooks (listed below) |
| Routines | 1 | A weekly terms-and-links check, **off by default** |
| Plugins | 0 | None included |
| Issue list | 6 items | Common small website or account issues, each with the documented fix and a source link |

| Skill | When it is used |
|---|---|
| `boring-company-getting-started` | Use when the owner chats for the first time, or asks to redo setup, to configure this unofficial The Boring Company helper. |
| `boring-company-diagnose-issue` | Use when the owner describes any The Boring Company website or account problem, to triage it against the issue list before anything else. |
| `boring-company-shop-order-and-privacy` | Use when a Boring Company shop order arrived damaged, or the user wants a privacy request about shop data drafted. |
| `boring-company-find-official-ticket-link` | Use when the user asks where to buy Vegas Loop tickets or whether a ticket seller is the real one. |
| `boring-company-scam-and-phishing-triage` | Use when the owner pastes a link, email, text or DM that claims to be The Boring Company, asks for money, codes or logins, or looks suspicious. |
| `boring-company-escalate-to-official-support` | Use when no documented fix applies, a fix failed twice, or only the company can resolve it, to build an escalation packet the user sends. |
| `boring-company-links-and-terms-check` | Use when the owner asks to re-check links and terms, or before relying on a link older than 7 days. |

**Shared house-style rules:** about half of this template's text is house-style rules (security, first-run, limits, escalation and weekly-check wording) shared across Rob's unofficial support bot templates. The company-specific part is mainly the issue list and the topic skills.

**Sources and quotes:** the issue list cites its sources with links. Where the JSON quotes a company's terms, the quote is short, is attributed, and names the source page with a link.

## How to use

These are setup steps, not tested results. No one has imported this draft into Grok Bot.

1. Download [`boring-company.json`](boring-company.json) and open it. Read the profile, memories, skills and routine so you know what the bot will be told to do.
2. In Grok Bot, ask your bot to create a new bot from this template file, using the JSON's profile, memories, skills and routine as its instructions.
3. Review the new bot's memories and skills before you use it. Connect any official connector only if you choose to.
4. Start a chat. The first-run skill shows the "What I will not do" list and asks its setup questions one at a time.
5. The weekly terms-and-links check stays off unless you turn it on.

## Status

- **Unpublished draft. Not tested in Grok Bot or against any company's systems. Not listed in any marketplace.**
- Drafted Oct 25, 2026 as one of twelve standalone unofficial support bot templates (Rob's decision of Oct 25, 2026: no merges). This repository publishes the second-pass draft (`drafts-v2`).
- It is guide-only wherever a site's terms forbid, restrict or have not been checked for automation: it explains steps and drafts text, and you do the clicking.
- **UNVERIFIED items:** the JSON marks 4 items as UNVERIFIED (for example, pages that could not be opened when it was drafted on Oct 25, 2026). Treat those as unconfirmed.
- No demo GIF or screenshots are included, because the template has not been run.

## License

MIT License. Copyright (c) 2026 Rob Domaine / Omnipotent Media LLC. See [LICENSE](LICENSE).

## Credits

- Inventor and publisher: Rob Domaine / Omnipotent Media LLC
- Builder: Jenny Echo

Repository: https://github.com/OmnipotentCEOxJenny/unofficial-boring-company-support-bot-template
