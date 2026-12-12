# Workspace Instructions

Published copy: https://github.com/tenlyc/starlims-agents

## STARLIMS

- Never check in a STARLIMS item autonomously.
- After checkout, editing, validation, and save are complete, leave the item checked out and tell the user to perform Check In manually.
- After every STARLIMS item modification, always Save the local working copy to the STARLIMS server and report whether the server sync succeeded. Do not stop after editing only the local file.
- Only call a STARLIMS Check In operation when the user explicitly requests Check In in the current conversation.
- Use `CHS` only as the default when initiating a new STARLIMS form checkout. Never use a configured/default language to Save an existing form checkout.
- A new form checkout can leave `LIMSSOURCECONTROL.LANGID` blank until the first Save. That blank value is normal. Check out with the intended language and continue; do not stop only because the new checkout language is empty.
- Before Save, verify the local form XML language (for example its `GetFormResources` URL `languageID`). Save the XML and CodeBehind with that language. After the first Save, `LANGID` is populated, and later saves must use that recorded language. If a populated `LANGID` does not match the local XML language, stop without saving and ask the user to re-checkout the intended language.
- When the user @-references a STARLIMS page, form, script, or datasource in chat, treat it as already checked out. Edit the local working copy and Save directly; do not call checkout again unless the user asks or Save fails because the item is not checked out. Re-checkout overwrites local edits.
- Never write UTF-8 BOM to STARLIMS working copies (especially `.xml` forms). PowerShell `Set-Content -Encoding UTF8` adds a BOM on Windows and will break Check In (`SyncDesignResources`: invalid data at root level). Prefer the editor/Write tools, or write UTF-8 without BOM.
- SSL block comments cannot contain `;` — the comment ends at the first semicolon. Write `/*text*/;` (semicolon after `*/`, never inside). After editing `.ssl` files, check Cursor Problems/linter for `ssl-lsp` errors before Save.

## STARLIMS HTML form XML namespace validation

- Treat namespace validation as a required gate whenever editing or saving a STARLIMS HTML form, including its CodeBehind. Check the local form XML immediately after checkout/read and again before Save; do not assume XML returned by the server or checkout tool is valid. This rule applies to `HTMLForms/XML`, not XFD forms, Resource import XML, or unrelated XML documents.
- Parse the XML with a namespace-aware parser. The root expanded name must be `{http://www.starlims.com/html}Form`. For generated or repaired HTML forms, use the standard complete declaration `<Form xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns="http://www.starlims.com/html">`. Preserve all three declarations through Save and Check In. Merely declaring `xmlns:xsi` or `xmlns:xsd` does not put the form in the STARLIMS namespace, and successful generic XML parsing alone is insufficient.
- Inspect descendant form/control elements as well as the root. They must retain the STARLIMS HTML namespace; detect accidental `xmlns=""` resets and serializer-generated prefixes that change namespace identity. Preserve intentional namespaces in embedded payloads, resource datasets, and attributes such as `xsi:type`; do not blindly rewrite every namespace or require a particular prefix spelling.
- If the default namespace is missing, stop the pending Save, repair the affected HTML form XML with the smallest change, then validate again. Preserve controls, GUIDs, events, resource URLs, language, and existing local edits. If a descendant has an empty namespace, inspect and repair that form/control subtree too; adding a root namespace alone does not override an explicit `xmlns=""`. Never re-checkout solely to fix this, and never overwrite another user's checkout.
- Before Save, also verify the existing checkout language against the XML `GetFormResources` language and ensure the working copy has no UTF-8 BOM. Save any repaired XML to the server even if the requested functional change was only in CodeBehind. Read it back with the same language and verify namespace identity and the intended diff; Save success alone is not evidence that the page can load.
- After saving an HTML form XML change, validate actual server form loading when MCP is available: call `/ServerScripts/Runtime_Support/_GetForm`, entry point `AssertPermisions` (this is the existing spelling), with `["Application.Form", "", "HTML"]`; then pass the returned DTO to entry point `GetForm` with `[formDTO, verifiedLanguage, false, "HTML", false]`. Use the actual form name and verified language, honor permission failures, and never bypass the permission check. Confirm that the response contains the generated form rather than an exception. This verifies server parsing/merging, not full browser or business-flow acceptance. If unavailable, clearly report that runtime loading remains unverified.
- For `System.InvalidOperationException: 不应有 <Form xmlns=''>` in `Runtime_Support._GetForm.GetForm`, inspect the XML of the form actually being opened. For a button/dialog error, trace `GetFormSource`/`ShowModalDialog` to the child form instead of assuming the parent page is defective. Fix only the affected form/language within the authorized scope, Save, verify runtime loading, and leave it checked out for manual Check In.

### Namespace loss recurring after Check In (2026-12-08)

- Incident: `ReceiveInLab.ClientPortalReturnReason` failed when opening the return-reason dialog. The parent page caught the loading exception and displayed the generic `ReturnFailed` message; this did not establish a task-status rejection or a failed database return operation. Trace the child form and server exception before changing business logic or data.
- Distinguish three copies: the local working XML, `LIMSSOURCECONTROL.XFDDOCUMENT` (active checkout or historical snapshot), and the published `LIMSXFDFORMDOCUMENTS.DOCUMENT` for each language. `FormProvider.GetXFDDocument` prefers the current user's matching-language checkout. Consequently, Save/readback/GetForm success while checked out does not prove that other users or the published form can load.
- In this incident, CHS `0.0.3` and ENG `0.0.4` history snapshots contained the default HTML namespace, but both published language documents later lacked it. Re-running `CheckInProvider.SyncDesignResourcesSafe` with only `xmlns` and `xmlns:xsi` still produced published XML without the default namespace. Using the complete standard root declaration above preserved it through CHS and ENG synchronization. This is an observed compatibility fix; do not claim that declaration order or the missing `xmlns:xsd` alone was independently proven to cause the defect.
- If the error recurs, compare the saved/history XML with the published documents and inspect the live `CheckInProvider.CheckInForm` / `SyncDesignResourcesSafe` path. Do not repeatedly apply a checkout-only fix, assume browser caching, or treat a correct history snapshot as evidence that the published document is correct. Language synchronization can rewrite other language variants of the same form, so inspect both CHS and ENG after the final operation.
- After an explicitly authorized Check In, verify that the checkout has ended, read back the published XML for every affected language, validate root and descendant namespace identity, and repeat the permission-checked `GetForm` calls. Test CHS, ENG, and an empty language argument when the actual request uses the session's default language. Run these checks after all language saves/check-ins/synchronizations are finished. If Check In is not authorized, leave the item checked out and explicitly label checkout-based verification; do not check in merely to complete testing.
- Calling `SyncDesignResourcesSafe` is a server write, not a read-only diagnostic: it can regenerate multiple language documents and design resources. Obtain authorization for the affected form/languages before direct synchronization or dictionary repair. Back up published XML and resources, keep the repair limited to namespace declarations, and compare controls, GUIDs, events, text, resource URLs, language, and resources afterward. Do not modify the global Check In provider or unrelated forms as an incidental workaround.
- For dictionary inspection through TENOSQL, use `:DSN := DICTIONARY;` before the SQL. Save successfully before execution. A failed write response does not establish whether data changed: read back the affected records before retrying. Direct dictionary UPDATE requires explicit authorization and an exact FORMID/language filter; prefer the supported form save/synchronization workflow within the authorized scope.
- Final evidence for this incident: Default Server CHS `0.0.5` was checked in; CHS, ENG, and default-language loading passed afterward with no active checkout. Both documents retained all 175 elements and their content. Evidence is in `outputs/clientportal-dialog-namespace-20261208/recurrence/`, especially `post-checkin-verification.json`. This establishes server parsing/merging, not a completed customer-return business test or acceptance in another environment. No additional English namespace edit was needed after the final cross-language verification.

## STARLIMS form resources and localization

- Use form Resources only for prompt text that code displays at runtime: validation messages, confirmation dialogs, success or failure notices, exception messages, and workflow-stage prompts.
- Do not add Resources for static designer text. Grid column captions, button captions, labels, and tab titles belong on the control in the form layout.
- Never hard-code those runtime prompts in page or HTML Form code. Reference them by Resource ID (for example, `form.Resources["ResourceId"]`). Use placeholders such as `{0}` for runtime values instead of concatenating localized sentences in code.
- Preserve existing Resource IDs when changing wording. New Resource IDs must be stable, descriptive, language-neutral identifiers and must have both Chinese (`CHS`) and English (`ENG`) values.
- After adding or changing any runtime prompt, provide the user with two importable Resource XML documents: one Chinese and one English. Include only the Resource entries added or changed in the current task; do not repeat unchanged existing Resources. Each document must use `<?xml version="1.0" encoding="utf-16"?>`, a `<Resources>` root, and paired `<Resource><Id>...</Id><Value>...</Value></Resource>` entries, with each ID and value kept together for direct copy/import.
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
