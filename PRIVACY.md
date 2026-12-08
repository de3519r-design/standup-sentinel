# Privacy Policy — Standup Sentinel

Effective date: 8 December 2026

Standup Sentinel is a read-only app for Jira Cloud, built on Atlassian Forge, with an assignable Rovo agent.

## What the app accesses
When a user asks the agent a question or opens the Sprint Health project page, the app reads Jira issue data for the requested project through the Jira REST API, using only the scopes `read:jira-work` and `read:jira-user`. It reads issue fields such as key, summary, status, assignee, priority, timestamps and comments metadata, solely to compute sprint summaries, stale-issue lists and standup digests.

## What the app stores
Nothing. The app does not store, persist, log or transmit any Jira or personal data anywhere. It uses no Forge storage and no external servers. All processing happens in memory inside Atlassian's Forge runtime and the result is discarded as soon as the response is returned.

## Third parties
No data is shared with, sold to, or processed by any third party.

## Contact
Questions about this policy: de3519r@gmail.com
