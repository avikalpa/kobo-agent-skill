# Kobo Agent Skill

**Own your Kobo hardware, and let your AI agent do the tinkering, with every trap already mapped.**

Setting a Kobo up the way you actually want (KOReader, NickelMenu, your own library, a pen you
already own, decent dictionaries, SSH and Tailscale that leave the battery alone) is a night of
forum archaeology. The first device behind this skill produced, in one night: 312 interface icons
filed in the library as unread "books", a NickelMenu that refused its whole configuration because a
label contained a colon, scripts emptied when the FAT partition went read-only mid-copy, and a Tailscale
node that could not sign in because `/var/lib` is a 16 KB memory disk.

This portable [Agent Skill](https://agentskills.io/specification) gives Claude Code, Codex or any
compatible agent those lessons up front, **without forcing my stack on you.** It finds out what you
have and what you want, offers each choice with a tested recommendation (and "skip" is always an
answer), checks your exact model and firmware before touching anything, and writes a **private
maintenance skill** for your own device.

```sh
npx skills add avikalpa/kobo-agent-skill --skill kobo
```

No custom CLI, browser flasher or mandatory software stack: a Markdown skill you can read first and use with the agent you already have.

## What you can do with a Kobo

A Kobo is more than a storefront for books. Depending on the model, firmware and your preferences, you can:

- **Choose how you read.** Keep Kobo's stock reader, try accountless sideloading where supported, or use [KOReader](https://koreader.rocks/) for its reading, PDF and customization tools.
- **Bring your own library.** Use KOReader with the OPDS catalog of a [calibre Content Server](https://manual.calibre-ebook.com/server.html), [Calibre-Web](https://github.com/janeczku/calibre-web), or another compatible server to browse and download books over your network.
- **Try a pen you already own.** Kobo's stylus works with Libra Colour, Sage, Elipsa and Elipsa 2E. Some third-party MPP pens are reported to work too. Check the exact pen and reader before buying; buttons and writing behavior can differ.
- **Make handwritten notes in KOReader.** Optional plugins such as [Ink Away](https://github.com/EmirErtorer/ink-away.koplugin) add notebooks and book annotation on supported setups.
- **Keep it all private.** The recommended stack for self-hosters, each piece optional and tested on a Libra Colour:
  - [Calibre-Web NG](https://github.com/avikalpa/calibre-web-ng): your calibre library and Ink Away handwriting sync on one server you run.
  - [kobo-private-stack](https://github.com/avikalpa/kobo-private-stack): SSH and Tailscale as menu switches, Tailscale off at home, signed updates when the Wi-Fi comes on, nothing running while it is off.
  - [indic-english-dictionary](https://github.com/avikalpa/indic-english-dictionary): an offline English dictionary for Bengali and Hindi readers (early: entries are being drafted, and review has not started).

The catch? Every reader has a different mix of firmware, apps, books, settings and habits. This skill starts by finding out what you have and what you want; it checks current compatibility before suggesting changes.

## Why a skill instead of a CLI?

A setup script can be useful, but your device and preferences will change. The public skill teaches an agent how to investigate; the private one remembers *your* setup for next time.

```text
Public kobo skill                      Your private maintenance skill
─────────────────                      ──────────────────────────────
Kobo gotchas and upstream sources  ──► Your model, firmware and apps
Backup and compatibility workflow      Your library, pen and preferences
How to verify changes                  Your backup paths and history
```

The private skill stays in a location you choose. Review it before sharing or committing it: device details, service addresses, backup paths and reading habits may be personal.

## Install

With Node.js installed, use the [skills CLI](https://github.com/vercel-labs/skills) to choose your agent and installation scope:

```sh
npx skills add avikalpa/kobo-agent-skill --skill kobo
```

Add `-g` if you want the skill available across projects. You can also copy [`skills/kobo/`](skills/kobo/) into your agent's skill directory as `kobo/`: for example, `~/.claude/skills/kobo/` for Claude Code or `~/.agents/skills/kobo/` for Codex. Restart or start a fresh session if your agent doesn't see it yet. Check your agent's documentation for its current discovery rules.

Read [`SKILL.md`](skills/kobo/SKILL.md) before installing a skill from any source. It contains instructions for an agent, not an installer; it does not include a firmware image or executable setup script.

## Use it

Connect your Kobo over USB when you are ready, then try:

> Use the kobo skill. I've just bought a Kobo. Help me understand my options, inspect it and create a private maintenance skill for me.

Or start smaller: “What can I do with a Kobo?”, “Can I use my existing pen?” or “Check my Kobo for updates.” You can ask Claude Code for `/kobo` or select `$kobo` in Codex if your installation exposes it that way.

For setup and maintenance, a local agent needs access to the mounted reader. Internet access is needed to check current releases. Some steps need you at the device, such as confirming a prompt, testing a pen or checking the screen after an installation.

The skill asks the agent to identify the device, preserve your data, explain a concrete plan and obtain the required authorization before changes. A storage backup is valuable, but it is **not** a complete firmware recovery image. Firmware and third-party tools change; always check the linked upstream sources for your actual device.

## Contributions

Corrections, tested device reports and clearer instructions are welcome. Please distinguish a physically tested result from a simulator or an assumption, and include the model, firmware and software versions. Remove serial numbers, account details, books, notes and private addresses from reports.

This project is independently maintained and is not endorsed by Kobo or the projects it links to. Its instructions are available under the [MIT licence](LICENSE); third-party software and firmware have their own terms.
