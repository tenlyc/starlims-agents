# Workspace Instructions

Published copy: https://github.com/tenlyc/starlims-agents

## STARLIMS

- Never check in a STARLIMS item autonomously.
- After checkout, editing, validation, and save are complete, leave the item checked out and tell the user to perform Check In manually.
- After every STARLIMS item modification, always Save the local working copy to the STARLIMS server and report whether the server sync succeeded. Do not stop after editing only the local file.
- Only call a STARLIMS Check In operation when the user explicitly requests Check In in the current conversation.
- Use `CHS` only as the default when initiating a new STARLIMS form checkout. Never use a configured/default language to Save an existing form checkout.
- Before editing or saving any checked-out STARLIMS form, read the active checkout language from the server source-control state (for example `LIMSSOURCECONTROL.LANGID` or an equivalent authoritative MCP result). Do not infer it from the page name, the user's description, the local folder, or the default language.
- Before Save, verify the local form XML belongs to that same language (for example its `GetFormResources` URL contains the matching `languageID`). Save the XML and CodeBehind using the exact server checkout language. If the server language cannot be established, or the local XML language does not match it, stop without saving and ask the user to re-checkout/synchronize the intended language.
- When the user @-references a STARLIMS page, form, script, or datasource in chat, treat it as already checked out. Edit the local working copy and Save directly; do not call checkout again unless the user asks or Save fails because the item is not checked out. Re-checkout overwrites local edits.
- Never write UTF-8 BOM to STARLIMS working copies (especially `.xml` forms). PowerShell `Set-Content -Encoding UTF8` adds a BOM on Windows and will break Check In (`SyncDesignResources`: invalid data at root level). Prefer the editor/Write tools, or write UTF-8 without BOM.
- SSL block comments cannot contain `;` — the comment ends at the first semicolon. Write `/*text*/;` (semicolon after `*/`, never inside). After editing `.ssl` files, check Cursor Problems/linter for `ssl-lsp` errors before Save.

## STARLIMS form resources and localization

- Never hard-code user-facing prompt text in STARLIMS pages or HTML Form code. This includes button captions, validation messages, confirmation dialogs, success or failure notices, exception messages, and workflow-stage prompts.
- Store every user-facing prompt in the form's Resources and reference it from code by Resource ID (for example, `form.Resources["ResourceId"]`). Use placeholders such as `{0}` for runtime values instead of concatenating localized sentences in code.
- Preserve existing Resource IDs when changing wording. New Resource IDs must be stable, descriptive, language-neutral identifiers and must have both Chinese (`CHS`) and English (`ENG`) values.
- After adding or changing any form prompt, provide the user with two importable Resource XML documents: one Chinese and one English. Include only the Resource entries added or changed in the current task; do not repeat unchanged existing Resources. Each document must use `<?xml version="1.0" encoding="utf-16"?>`, a `<Resources>` root, and paired `<Resource><Id>...</Id><Value>...</Value></Resource>` entries, with each ID and value kept together for direct copy/import.
- Resource XML delivery is required even when the STARLIMS plugin cannot save Resources automatically. Clearly state whether Resources were synchronized to the server or still require the user to import and save them manually.

## SSL language reference

When developing or diagnosing SSL and a built-in function, class, keyword, operator, or type is not documented locally, look it up in the unofficial STARLIMS v11 SSL reference: https://mahoskye.github.io/starlims-ssl-reference/

- Use it for built-ins (functions, classes, keywords, operators, types, SQL helpers). Prefer fetching the relevant reference page over guessing signatures or behavior.
- Workspace code and live STARLIMS behavior still take precedence if they disagree with the site.

## TENOSQL scratch datasource

`TENOSQL` is the shared scratch pad for ad-hoc SQL: test queries, inspect data, and diagnose production issues. Prefer it over creating one-off datasources or editing unrelated SQL.

- STARLIMS URI: `/Applications/RunCreateResultsEntryRunApprov/RUNBUILD_RESENT_APPROVE/DataSources/TENOSQL`
- Workflow: write the SQL in the local `.slsql` → `save_item` to the STARLIMS server → `execute_data_source` with that URI. Do not execute until Save succeeded.
- Prefer `SELECT` for investigation. Use `UPDATE`/`DELETE` only when the user explicitly asked to change data, and confirm the filter (for example `ORDNO`) before Save/execute.
- This item is a scratch pad. Do not Check In leftover test SQL. After a session, leave the working copy as-is unless the user asks to restore it.
