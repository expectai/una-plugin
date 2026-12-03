---
name: passport-updates
description: Preview, confirm, cancel or recover an edit to a selected Business Passport field.
---

Use `preview_passport_update` with the verified company number, exact field key and the user's proposed answer. Show the company name and number, field, current answer or known evidence, and proposed value. Ask for confirmation and wait for the reply. A changed value or company needs a new preview.

On confirmation call `confirm_passport_update` with that preview ID. On cancellation call `cancel_passport_update`. A stale preview requires presenting the latest state and obtaining fresh approval. After an ambiguous failure, retry the same confirmed preview or re-read the field; represent an uncertain write as uncertain. Describe a recorded answer as user-entered and include the score only if Una returns it.
