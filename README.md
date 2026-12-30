# Čeština 1.1.2 pro Hermes Agent 1.1.2

Číslo vydání češtiny odpovídá verzi Hermes Agenta, proti které jsme překlad ověřili. Nejde o minimální požadovanou verzi. V jiných verzích se mohou některé texty lišit nebo zůstat anglicky.

**Czech language pack 1.1.2 · tested against [Hermes Agent v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2).** The pack version identifies the target release, not a minimum requirement.

## Změny v 1.1.2 / Changes in 1.1.2

Nově česky: historie verzí souborů a jejich obnovení, správa paměti, schvalování úprav a obnova po chybě při spuštění. Upravili jsme také nápovědu k příkazům a informace o sdílení statistik.

**Oprava upozornění na soukromí:** V češtině 1.1.1 jeden dialog zaměňoval soukromou diagnostiku za veřejný souhrn. Při soukromém odeslání diagnostiky týmu Nous se přikládají úplné protokoly. Pravděpodobně obsahují části konverzací, výstupy nástrojů a cesty k souborům. Přístup mají pouze pracovníci Nous a pověření moderátoři Discordu. Balíček se po 14 dnech automaticky smaže. Samotná instalace češtiny nic neodesílá.

New Czech copy covers file history and restore, memory management, edit approvals and startup recovery. Command help and usage-statistics notices have also been updated.

**Privacy notice correction:** One Czech confirmation in 1.1.1 described a public summary instead of a private diagnostic upload. Private diagnostics include full logs likely to contain conversation content, tool outputs and file paths. Only Nous staff and allowlisted Discord moderators can view the bundle. It is automatically deleted after 14 days. Installing the language pack sends no diagnostics.

## Instalace / Install

```bash
hermes plugins install ostravajih/hermes-lang-cs --enable
hermes config set display.language cs
```

Pro aktualizaci dříve nainstalovaného balíčku ze stejného zdroje použijte / To update an existing installation from the same source:

```bash
hermes plugins install ostravajih/hermes-lang-cs --force --enable
```

V aplikaci Hermes Desktop vyberte **Nastavení → Vzhled → Jazyk → Čeština**. Po aktualizaci aplikaci znovu otevřete nebo přepněte jazyk na angličtinu a zpět. Terminálové rozhraní spusťte znovu.

Select **Settings → Appearance → Language → Čeština** in Desktop. Reopen Desktop or switch languages to reload an updated catalog. Restart the TUI to pick up changes.

## Rozsah překladu / Coverage

| Rozhraní / Surface | Klíče balíčku / English keys | Soubor / File |
| --- | ---: | --- |
| CLI, gateway, platformy | 3 704 / 3 704 | `locales/cs.yaml` |
| Terminál / Ink TUI | 1 482 / 1 482 | `locales/cs.tui.yaml` |
| Hermes Desktop | 7 873 / 8 032 | `locales/cs.desktop.yaml` |

Desktop zahrnuje 1 292 položek `redesign.*` pro nové rozhraní. U 159 klíčů se používá výchozí text. Jde zejména o programově sestavované věty s podmínkami, množným číslem a seznamy. Počty měří přítomnost klíčů, nikoli podíl všech textů na obrazovce. Balíček nepřekládá samostatný webový panel.

Desktop includes 1,292 `redesign.*` entries. The remaining 159 keys use the app defaults, notably conditional functions, plural forms and arrays that cannot be represented faithfully by a single text template. Two entries receive English nouns at runtime; one is an empty suffix. Key coverage is not a measure of every visible string. This pack does not modify the separate web dashboard.

Verified against the English catalogs in [Hermes Agent v1.1.2](https://github.com/NousResearch/hermes-agent/tree/v1.1.2). The plugin contains YAML catalogs and a no-op `register()` for installer compatibility. No network access or extra dependencies. The separate proposal to bundle Czech is [NousResearch/hermes-agent#105503](https://github.com/NousResearch/hermes-agent/pull/105503).

## License

MIT — see [LICENSE](LICENSE).
