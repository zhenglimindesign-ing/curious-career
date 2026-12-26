# Using Curious Career

[Back to the collection](README.md)

## Without an installation

Download [start.html](dist/start.html) and open it locally. The guide has no remote scripts, account connection, built-in analytics or storage. It prepares text. It cannot read your conversations or run an AI model. Use the copy button or select the text yourself. Review it before using it with your preferred assistant.

Start with public criteria. Keep your employer, pay history, contacts and application files out of public queries. An assistant that has already seen your shortlist cannot certify independent discovery. For a better check, first collect a dated list in a separate context. Only then compare with prior results. Use a fresh, non-identifying brief if needed.

## Plugin or individual skills

The [combined ZIP](dist/curious-career.zip) contains a portable `plugin.json` at the root and 3 skills under `skills/`. If your host accepts that format, use its plugin importer. A single-skill ZIP contains just one named folder with its `SKILL.md`. Inspect the instructions first. Only use an upload option that is present and permitted on your account. An archive of this entire repository is a source download. Choose the file under `dist/` for a plugin or a single skill.

**Codex CLI** · With a recent version that supports `codex plugin`, run these commands from the root of the downloaded or cloned source. Keep the folder available while it is a local source.

```sh
codex plugin marketplace add .
codex plugin list --available --marketplace curious-career-collection --json
codex plugin add curious-career@curious-career-collection
codex plugin list --marketplace curious-career-collection --json
```

These commands were checked with Codex CLI 0.172.0-alpha.2. The first list shows what is available. After installation, look for `"installed": true` and `"enabled": true` in the second list.

Start a fresh conversation and explicitly choose the skill you want. Try this request with Search Audit.

> An alert searched for Product Lead. Today a Product Owner role with roadmap authority is open. Its opening date is unknown. Is this a confirmed miss?

**ChatGPT** · Where individual skill uploads are available, use the Skills tab in Plugins, then Add and Upload from your computer. Select one individual skill archive. Availability depends on the product and workspace. If unavailable, the plain-text route still works. Live discovery needs web access.

## Recurring delivery is a separate choice

1. Verify a single output with a safe example. In the guide choose a method with *Plan a routine*. Replace all placeholders and change the suggested times. The example run limit is editable.
2. Paste the draft in a private destination with a scheduler that can access the selected source at run time. Review its proposed scope, cadence, end and destination. If a control is unavailable, use a single run. Never assume an installed plugin, a project file or a past chat is visible to a scheduled process.
3. Confirm the task separately. Check the scheduler’s actual saved settings and the first delivered result. For missing context, reduce the scope or pause. To stop, use the task’s pause or delete control. Removing a plugin is separate from stopping a task.
4. Check release notes when updating. Review older tasks separately. Copies of a shared task do not automatically inherit later edits. Never share a personalized task link without checking its complete instructions.

Your assistant or scheduler may use plan allowances or incur costs under your own account. Do not post private material in issues, screenshots, contributions or task templates.

## Format references

[Agent Skills](https://agentskills.io/specification) · [Plugin packaging](https://developers.openai.com/plugins/build/plugins) · [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) · [Scheduled tasks](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt) · [Sharing](https://help.openai.com/en/articles/7925741-sharing-conversations-and-scheduled-tasks-in-chatgpt)
