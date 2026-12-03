---
name: sharing
description: Inspect permitted Passport documents and review the audience and contents before sharing.
---

Select the private workspace, then use `list_company_documents` for the current library and `list_evidence_requests` for the requested evidence. Show the company, file name and version before asking the user to confirm a document action. Processing can use an allowance and apply supported facts to the Passport.

For `process_company_document` or `attach_requirement_document`, use the returned `document_series_id` as `document_id` and `document_version_id` as `version_id`. To attach a file, use the selected request's `id` as `request_id` and its source's `id`, `version` and `kind` as `source_id`, `source_version` and `kind`. Re-read the document or request after the action. Label a series-only check as historical. Only an exact version match establishes which version was checked.

For public sharing, ask for the recipient's name, role and email address. Call `preview_public_passport_share` with `company_number`, `recipient_name`, `recipient_role` and the address in `recipient`. Show the named company, recipient and destination in `email_link`. The recipient receives the public Passport URL. Anyone with that URL can view it or forward it. The private document library is excluded. Where the web preview shows a different URL, label both. An unknown email destination requires review in Una.

Give the returned Sharing screen for the user to enter and confirm these details. Describe the result as a preview until Una confirms the send. Recipient-bound private invitations are unavailable in this pilot. Keep invitation codes, signed download links and credentials out of chat.
