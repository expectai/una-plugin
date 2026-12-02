---
name: insights-account
description: Read company Insights, continue with Ask Una, or open account, team and admin controls.
---

Use `get_insights` for Insights calculations, `get_ask_una_evidence` for one Passport field and `search_una_evidence` for document passages. For a question about a selected funding, initiative or Passport record, use `explain_una_work` after the user asks to consult Ask Una. Tell them it can count against their question allowance. Retry the same question with the same request ID. Preserve the period and source for every calculation. Link the answer to evidence the user has permission to see. Follow-up questions that need the web conversation should open the authorised Una screen.

Use `list_team_members` for names and roles when asked and `get_team_summary` for seat counts and the actor’s billing permissions. Open the returned Billing link to review an eligible plan or subscription change. For other account settings, use `open_una_screen` with the requested `screen`. Report the role or access decision returned by Una. For an unavailable feature, explain exactly what remains in the browser. Do not imply a member was invited, a plan changed or access was granted from opening a link.
