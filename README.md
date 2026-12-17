# SmartGenie plugins for Claude Code

The smartgenie marketplace: one place for every SmartGenie product's Claude Code plugin.

```
/plugin marketplace add SmartgenieUK/smartgenie
/plugin install cookie-consent@smartgenie
/plugin install devgenie@smartgenie
```

| Plugin | What it does |
|---|---|
| [devgenie](https://github.com/SmartgenieUK/devgenie/tree/main/plugins/devgenie) | DevGenie: governed, spec-first AI software delivery for Claude Code, with an independent server-side rating gate, per-task token metering and an audit-grade decision trail. |
| [cookie-consent](plugins/cookie-consent) | SmartGenie Cookie Consent: add a GDPR and CCPA compliant cookie banner to your site, check it is live, change its look and wording, and read your cookie scans. |

## Already added SmartgenieUK/devgenie before?

`/plugin marketplace add SmartgenieUK/smartgenie` then fails with "Cannot add marketplace "smartgenie": its source doesn't match its extraKnownMarketplaces entry". Switch without reinstalling, so DevGenie keeps its settings and sign-in:

1. Open your Claude Code user settings: `~/.claude/settings.json` (Windows: `%USERPROFILE%\.claude\settings.json`).
2. Under `extraKnownMarketplaces` → `smartgenie` → `source`, change `"repo": "SmartgenieUK/devgenie"` to `"repo": "SmartgenieUK/smartgenie"` and save.
3. Run `/plugin marketplace add SmartgenieUK/smartgenie`. DevGenie stays installed; Claude Code may say some changes arrive with the next version.

Do not remove the old marketplace instead: `/plugin marketplace remove` uninstalls DevGenie and deletes its saved data.

More at https://www.smartgenie.co.uk/plugins. Support: support@smartgenie.co.uk.
