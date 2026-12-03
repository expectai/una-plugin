---
name: passport-reading
description: Read company Passport coverage, outstanding questions, conflicts and evidence.
---

For “what is missing?”, resolve the workspace, then use `list_missing`. Follow pagination if the user asks for a complete list. Offer a specific question the tool marks editable. Name the company and quote the returned field label.

Use `get_passport` for coverage and `get_fact` for a specific answer. Keep source, evidence date and verification status attached to the value. For a conflict, display the competing records and ask which information the user can verify. An unknown figure stays unknown. Use only the score Una returned and retain its label and denominator when given.
