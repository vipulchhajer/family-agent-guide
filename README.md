# Family agent guide

**One AI agent, shared by a household, in the group chat you already use.**

Most of us use AI alone, in our own chat. But a lot of home life is shared: the budget, the kids' calendar, the to-do list, who's handling what. My wife and I each used AI for parts of it, separately, and kept handing context back and forth. So we built one agent that both of us talk to in the same group chat, and that actually does the work, with a yes from one of us before anything changes.

Going from single player to multiplayer is what made it useful.

This repo is **one way we did it**, written so you (or your AI) can decide what fits your household and build your own. It isn't the only way or the authoritative way.

It's a personal project, shared as is. It isn't security, financial or legal advice, so check anything that matters for your own household.

## Why this matters

A shared agent helps most with tasks where:

- **The information comes from more than one person.** "Was this charge yours or mine?" "Who's picking up on Thursday?"
- **The result affects more than one person.** A shared budget, a family calendar, a holiday card list, a joint to-do list.

A personal assistant can't see half the picture. A shared one can ask both of you, notice when you disagree, and keep one record you both trust.

## What ours does

- **Runs our weekly spend review.** It reads a transaction export, sorts each charge, asks us about the unclear ones in the chat, and updates the numbers after a yes, wherever you choose to see them: a spreadsheet, a page it makes, or your own review page.
- **Manages the family calendar.** Adds events, and changes or deletes them after a yes.
- **Tracks our joint to-dos and reminders,** and nudges whoever a task is for.
- **Works on shared sheets and docs we allow,** like the address list for holiday cards.
- **Reads photos and forwarded email** we send it, as information only.

## What it runs on

- **Telegram.** A private group with the two of us and a bot. Telegram is easy for bots. Other chat apps can work too, but this guide assumes Telegram.
- **Claude Code** as the agent, running unattended on a computer that's always on. Ours is a small rented cloud server, a few dollars a month; a spare computer at home works too.
- **Connectors** to Google Calendar, Google Sheets and Docs, and a mailbox of its own.
- **Guardrails written in code,** not left to the AI's judgment: a referee that checks every action, and a note-taker that keeps an independent record of the chat. [SETUP-GUIDE.md](SETUP-GUIDE.md) explains why.

## What it takes

- A Claude subscription that includes Claude Code. (The ideas carry over to other agents too.)
- A small cloud server, or a spare computer that never sleeps.
- An afternoon to set up the basics, then small changes over a few weeks. You don't have to write the code yourself: we described what we wanted and Claude Code built it, one change at a time.
- Someone in the household willing to be the admin and maintain it.

## Build your own

Point your AI assistant (Claude, Claude Code, ChatGPT or another) at this repo and ask:

> Read the family agent guide in this repo and help me set up my own shared family agent. Start by asking me the questions in SETUP-GUIDE.md.

- [SETUP-GUIDE.md](SETUP-GUIDE.md): the architecture, the choices you'll make, the guardrails and why, build steps, and lessons learned.
- [SPEND-TRACKER.md](SPEND-TRACKER.md): how the shared spend review works, if you want one.
- [templates/](templates/): starting points for the agent's house rules, its locked-down settings and the spend rules.

## Before you try it

- **It's a project, not a product.** You maintain it, and things break when tools update.
- **Be careful with money.** Ours never moves money, never writes to a bank and never repeats account or card numbers. We'd keep it that way.
- **Anything it reads can try to trick it.** Emails, photos, shared docs and web pages can hide instructions. Limit what it reads, and keep every action that matters behind a yes.
- **Everything in the group is shared.** Both of you see every message, so decide up front what stays private.

AI assistants will probably offer shared, family versions of this before long. Until then, this is what worked for us.
