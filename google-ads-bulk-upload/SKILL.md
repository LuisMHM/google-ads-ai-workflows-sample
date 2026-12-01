---
name: google-ads-bulk-upload
description: Partial excerpt of a Google Ads Editor import preparation and validation skill. Full build and troubleshooting procedures are intentionally omitted.
---

# Google Ads Bulk Uploads — partial excerpt

Create Google Ads Editor import files that implement the requested changes with identifiable entities and reviewable effects.

## Scope and inputs

- Identify the destination first: Google Ads Editor imports, Google Ads website bulk uploads, API requests, and Merchant Center feeds are different formats. This skill covers Editor.
- Resolve the target account from a current export or other user-provided evidence. Preserve identifiers and campaign/ad group names exactly.
- Use the latest available account export as the existing-state baseline; record its date and any uncertainty about subsequent changes. Preserve originals and save versioned outputs.
- Carry forward user-approved budgets, targets, statuses, and other decisions. Label new assumptions as proposals. Keep unresolved placeholders out of import rows.
- Stage new launch entities paused by default unless the user specifies otherwise. Preserve existing entities' statuses unless a change is requested.

## Selected validation checks

- Reconcile intended entities and parent relationships with the requested build and account export. Check geography, URLs, statuses, duplicates and dependencies.
- Validate the serialized CSV, not just the objects used to generate it: unique headers, consistent row widths, escaping, required fields and supported field values.
- Check proposed search-term exclusions against enabled keywords and converting queries at the intended scope. Keep missing shared-list contents explicit.
- Distinguish local file checks, Editor preview acceptance and live posting. Do not claim acceptance or posting without evidence of that specific state.

## Authorization boundary

Preparing or reviewing a file does not authorize account changes. Resolve the account and exact scope before any external action. Do not infer permission to post from a request to prepare a sheet or preview an import.

The full entity schema, build instructions, references and client-specific troubleshooting evidence are intentionally omitted from this public excerpt.
