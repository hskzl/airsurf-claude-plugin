---
name: save-to-airsurf
description: Save decisions or follow-up work to Airsurf when the person asks to share them as a page, issues or a comment.
---

# Save the outcome to Airsurf

1. Identify the requested destination and content. Use the current issue or named team when unambiguous. If multiple teams or records match, show the choices and ask which one to use before writing.
2. Use the tools advertised by the connected Airsurf server. For a decision page, use `save_chat` if available. For follow-up work, use `create_issues` in the selected team (`workspace_info` can list teams). For progress on an existing issue, use `comment`.
3. Save a concise summary of the requested material with relevant links. If the write tool is unavailable or access was declined, return the prepared text and identify the missing permission or operation.
4. Report the IDs or links returned for successful writes. For a partial batch, distinguish the confirmed records from the remaining items. If a request times out after submission, check the destination using an available read tool before retrying. If the result cannot be verified, report it as unknown.
5. Offer undo only when the connected service supports it for the specific change.
