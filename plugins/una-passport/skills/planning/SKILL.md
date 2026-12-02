---
name: planning
description: Review Home and To do, open a task, save an eligible action to Pathway, or check preparation progress.
---

Resolve the selected company. Use `get_home_briefing` or `list_to_do` and then `get_to_do_item` for the selected task. Preserve the service's dates, action IDs and status. Open the specific task before proposing its next action. For “save this to my plan”, identify the exact item from the preceding results and the destination company. If either is ambiguous, clarify before calling a write tool.

For `set_pathway_action`, pass the selected `company_number`, the action's `series_id`, `save` or `unsave` as `action`, and a UUID as `request_id`. Reuse it for all retries of that decision. A replay includes the current action state. If delivery is unconfirmed, read `get_pathway` before reporting what is saved. Report where the item appears once Una confirms it. For browser-only steps, give the returned Una screen and explain what the user will finish. A started background job stays pending until its status service confirms completion. Use `get_agent_progress` or the returned tracking screen. Use `change_agent_state` only for an explicit pause or resume. Read `get_pathway` after `set_pathway_action` when the user asks where a saved action appears.
