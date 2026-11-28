# Hindsight privacy policy

Last updated: 28 November 2026

Hindsight is an Atlassian Forge app for Jira Cloud, with optional Confluence Cloud support. It runs entirely on Atlassian's infrastructure
("Runs on Atlassian"). It makes no calls to servers outside Atlassian.

## What Hindsight reads

- Issue summaries, descriptions and comments in the Jira projects an admin chooses to watch.
- If an admin connects Confluence: pages the app can access, but only pages that mention an issue in a watched
  Jira project are processed. Hindsight never writes to Confluence.
- The Atlassian account ID of the person who wrote a comment or page edit that records a decision.
- Teams, teammates, goals and pull requests from the Atlassian Teamwork Graph, read as the viewing user when a
  decision is shown, and cached for 30 minutes.

## What Hindsight stores

All data is stored in the app's own Forge SQL database and Forge key-value store, inside your Atlassian site's
data residency region:

- Decisions it finds: title, statement, reason, rejected options, status, and a short quote from the source
  comment or page with a link back to it.
- The Atlassian account ID and display name of the decision maker.
- An activity log of what the app did (for example "captured CHK-D1"), and usage counters for AI calls.

Hindsight does not store emails, passwords, or any data from outside your Atlassian site.

## AI processing

Text is processed by Forge LLMs, which Atlassian hosts. Atlassian does not use this text to train models. Text
inside comments is treated as data and never as instructions.

## Who can see it

A person sees a decision only if they can open at least one Jira issue or Confluence page it came from. Admin settings are visible
to Jira admins only.

## Deletion

- If a source comment is deleted, Hindsight erases its stored quote and marks the source as deleted.
- If a source Confluence page is deleted, the same happens within an hour.
- Uninstalling the app deletes all of its stored data, following Atlassian's Forge data retention rules.

## Contact

Questions about this policy: open an issue in this repository or use the support contact on the app's
installation page.
