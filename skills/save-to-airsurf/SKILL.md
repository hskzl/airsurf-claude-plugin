---
name: save-to-airsurf
description: Save decisions or follow-up work to Airsurf when the person asks to share them as a page, issues or a comment.
---

# Save the outcome to Airsurf

1. Identify the requested content and destination. Use `workspace_info` to resolve team keys and `search` to resolve projects by title when those tools are available. When titles match multiple records, show their returned team, key or link and wait for the person's choice. Use the selected project's stable ID or key in the form accepted by the write tool and the selected issue or team's key for issue or team arguments. If the write tool only accepts the ambiguous title, return a draft and explain what prevents targeting the selected record.
2. Use the write tool advertised by the connected Airsurf server. Use `save_chat` for a decision page in Saved AI chats, `create_issues` for follow-up issues and `comment` for progress on an existing issue. If the write tool is unavailable or Airsurf denies access, stop the write and return the prepared text with the reason. Keep the requested destination.
3. Report only writes that the service confirms, and use the IDs or links it returns for those records. For a partial batch, identify each confirmed, refused or unprocessed item. Resume only the items Airsurf confirms it did not write, after resolving the failure.
4. If a response is missing or inconclusive, use an available read tool on the selected destination to look for the specific change. A matching title alone cannot verify the write. If the result is still uncertain, report it as unverified. Retry only after confirming the item was not written or when the service guarantees replay of the same request without creating duplicates.
5. Offer undo only when the connected service supports it for the specific confirmed change.
