# RSI Paper Tracking

![A pelican pedals uphill to catch new RSI papers from a team of agents in a cloud](./assets/chasing-rsi.svg)

This repository tracks research on recursive self-improvement (RSI), autonomous research agents, and the data feedback loops that support them. It contains an automated daily report archive, a curated collection of paper summaries, and the materials needed to run either workflow yourself.

## Set up the daily scheduled task

1. Open the [scheduled-task template](./track_RSI_paper_scheduled_task_template.md) and copy the prompt under **Copy this prompt**.
2. Paste it into a dedicated Codex chat with web access and run it once. Check the report, its primary-source links, and its coverage notes.
3. Ask Codex to schedule the prompt daily at **09:00 Asia/Hong_Kong**, or at a time that works for you. Select the option to continue in the same chat so future runs can use prior reports for deduplication.

The template works without access to this repository, previous reports, or a separate ledger. It posts the full report in the scheduled chat, including a short coverage note on days with no new verified findings. If you want your own GitHub archive, explicitly configure a repository you can write to and verify that the scheduled task can publish there. Copying the template does not automatically publish reports to this repository.

See the [Codex scheduled tasks guide](https://learn.chatgpt.com/docs/automations?surface=codex) for scheduling and permissions.

## Use the RSI paper summary skill

Copy the entire [skill directory](./summerize_RSI_paper_skill/) to `~/.agents/skills/summarize-rsi-paper/` for personal use, or to `.agents/skills/summarize-rsi-paper/` in your project. Keep `SKILL.md`, the references, and the agent metadata together. In Codex, invoke `$summarize-rsi-paper` with an arXiv link or a paper PDF.

> Use $summarize-rsi-paper to review the attached paper. Explain what is new, how the improvement loop works, and what the experiments establish.

The skill is designed for close reading of individual papers. It distinguishes what actually improves from what stays fixed, traces the feedback and selection process, and grounds the summary in a worked example and the strongest available evidence. See the [Codex skills guide](https://learn.chatgpt.com/docs/build-skills) for installation details.

## Automated daily reports

Browse the [daily report archive](./auto_daily_update/). Each dated Markdown report brings together notable new papers, substantial revisions, and material code or data releases. Reports distinguish direct RSI findings from related evaluation work and flag gaps in source coverage.

## Manually checked papers

The [curated paper index](./manually_checked_paper/README.md) lists papers I found interesting enough to review in more depth. Each title links to a detailed Markdown summary. This collection reflects my research interests; it is not a comprehensive survey or a ranking.
