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

Remove the old marketplace, then add this one and reinstall:

```
/plugin marketplace remove smartgenie
/plugin marketplace add SmartgenieUK/smartgenie
/plugin install devgenie@smartgenie
/plugin install cookie-consent@smartgenie
```

Removing the old marketplace uninstalls DevGenie, so sign in again after reinstalling.

If `remove` says the marketplace is not found and `add` still fails with "its source doesn't match its extraKnownMarketplaces entry", open `~/.claude/settings.json` (Windows: `%USERPROFILE%\.claude\settings.json`), delete the `smartgenie` entry under `extraKnownMarketplaces`, save, and run the add again.

More at https://www.smartgenie.co.uk/plugins. Support: support@smartgenie.co.uk.
