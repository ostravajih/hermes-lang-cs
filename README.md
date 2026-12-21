# hermes-lang-cs — Czech (Čeština) language pack for Hermes Agent

Czech interface strings for **Hermes Agent**: the core (CLI approval prompts, gateway replies,
tool verbs, tips), the Ink TUI (`hermes --tui`) and the Hermes Desktop app — from one pack.

Text-only: no code that runs, no network access, no permissions, no dependencies. Just catalogs.

## Install

```bash
hermes plugins install ostravajih/hermes-lang-cs   # or: hermes plugins install <catalog name>
hermes config set display.language cs
```

Restart any running gateway or TUI so the pack is picked up. In the Desktop app the language
appears in the language switcher as **Čeština**; `HERMES_LANGUAGE=cs` in `.env` still wins over
`display.language`.

Without the pack, a personal overlay also works: drop `locales/cs.yaml` (and optionally
`cs.tui.yaml` / `cs.desktop.yaml`) into `~/.hermes/locales/`.

## What is covered

| Surface | File | Keys |
| --- | --- | --- |
| Core (CLI, gateway, approvals, tips) | `locales/cs.yaml` | 3612 |
| Ink TUI | `locales/cs.tui.yaml` | 1468 |
| Hermes Desktop catalog | `locales/cs.desktop.yaml` | 6345 |
| Desktop redesigned shell (`redesign.*`) | `locales/cs.desktop.yaml` | 1232 |

Key sets are kept equal to the English catalogs of Hermes Agent `093df7b725` (2026-12-20), verified by
flattening both sides and diffing the key sets, including function-backed entries.

### Known fallbacks

Entries whose English value is a *function with branching* (plural counts such as `cron.count`,
`sidebar.messageCount`, or labels that swap on a condition such as
`assistant.thread.errorSwitchToModel`) cannot be expressed as a single template in the pack format.
163 Desktop keys are left out for that reason: 104 branching functions (plural counts, labels that swap on
a condition), 52 functions with a block body instead of a single template, five functions the dumper cannot
probe, one array value and one empty English string — 157 in the classic catalog and 6 in the redesigned
shell's copy modules.

A further 22 Desktop keys are listed in the English key list but carry no English value anywhere
accessible (`redesign.agentSettingsEditor.*`, 19 keys, and `redesign.readingWidthLabels.*`,
3 keys), so they cannot be translated and render in English. Two more — `skills.emptyNoneAvailable` and
`skills.emptyNoneFound` — stay English on purpose: the runtime passes an English noun (`plugins`,
`skills`, `tools`) into the template, so a Czech sentence would read mixed. Three Ink TUI keys
(`canonical.queue.imagesNotRestored`, `slash.retired`, `slashCmd.core.rewind.imagesKeptAsNotes`) are
also left out on purpose; the two media attachment tokens (`libText.attachments.audioToken` / `.videoToken`)
stay English verbatim because the TUI parses `[[ Audio: … ]]` / `[[ Video: … ]]` back out of the input.

Everything else is translated rather than replaced by a wrong Czech form ("1 zpráv"). The core catalog
has no such gaps: positional `{0}` templates cover every function-backed entry there.

`settings.sessions.defaultDirUpdated` is a special case: its English value takes an optional keyboard
shortcut and wraps it in brackets only when present, which a pack template cannot do, so it is left out
and renders in English.

Two strings in `locales/cs.yaml` (`display.verb_connector.search` / `.default`) drop an invisible
zero-width space that the upstream English catalog keeps for spacing; the install scanner flags it
as a HIGH-severity finding, and the visible result is identical without it.

## Where the translations come from

Hand-reviewed Czech catalogs maintained at
[ostravajih/hermes-agent `feat/i18n-czech`](https://github.com/ostravajih/hermes-agent/tree/feat/i18n-czech)
(upstream PR [NousResearch/hermes-agent#105503](https://github.com/NousResearch/hermes-agent/pull/105503)),
synced against `upstream/main` (`093df7b725`) on 2026-12-21. This pack ships the same text so Czech users are not
blocked while that PR waits for review; if the PR lands, the bundled locale and this pack agree.

## License

MIT — see [LICENSE](LICENSE).
