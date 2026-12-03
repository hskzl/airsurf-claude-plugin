---
name: airsurf-context
description: Pull the brief, decisions and open issues of an Airsurf project or issue before working on it. Use when the person names an Airsurf issue key (like WEB-12), a project, or asks to "work on" something tracked in Airsurf.
---

# Load the context from Airsurf first

Before writing code for tracked work, read what the team already decided, so the change matches it.

1. Use the tools offered by the connected Airsurf server. Look up an exact issue key with `get_issue` or `read`, and a title with `search`. If multiple records match, show the team, record key or link returned for each candidate and wait for the person to choose. Use the selected record's key for subsequent calls.
2. Read the selected record with `read` if available. Use `get_related` to find linked pages, designs, issues and events when the server offers that operation. If access or an operation is unavailable, explain which part of the context you could retrieve.
3. Read the linked brief or spec pages that matter. Note decisions, constraints and open questions.
4. Summarize what you found with links returned by the service. Point out any conflict between the request and a recorded decision.
5. For work on a branch, use `get_branch_name` if available. If the person asks to link a pull request, use `link_pull_request` for the selected issue. If the connection refuses the write or does not offer the tool, explain the reason and share the pull request URL for manual linking. Say it was linked only if Airsurf confirms the link or an exact issue read shows that pull request. Otherwise report that its status is unverified.
