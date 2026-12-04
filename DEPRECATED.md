# Deprecated — ksf_Forms

**Status**: Deprecated. Superseded by `ksfraser/ksf-formbuilder` (standalone) and
`ksfraser/ksf_FA_FormBuilder` (FrontAccounting adapter).

## Reason for Deprecation

- Requires PHP ^8.1 (uses `match()` expressions), incompatible with the KSF
  platform PHP 7.3 floor.
- Built around Contact Form 7 (CF7) / WordPress integration, which is not part
  of the KSF FrontAccounting stack.
- No schema xref / relationship map between forms and FA module records
  (debtor, contact, lead, household).
- No portal vs. internal user access-tier separation.

## Replacement

| Function | Replacement |
|----------|-------------|
| Form builder business logic | `ksfraser/ksf-formbuilder` (`ksf_formbuilder` repo) |
| FA adapter (controllers, actions, submit endpoint) | `ksfraser/ksf_FA_FormBuilder` (`ksf_FA_FormBuilder` repo) |
| Form field schema xref (`source_module`/`source_field`) | `ksfraser\FormBuilder\Dto\FormFieldDto` — already has `source_module`/`source_field` |
| Standard form templates (contact, lead) | `ksfraser\FormBuilder\Service\FormService::getStandardFields()`, `createContactForm()`, `createLeadForm()` |

## What Was Not Migrated

- CF7 shortcode generation (`toCf7Field()`, `generateCf7Shortcode()`) — WordPress-specific, not part of the KSF stack.
- `match()` expressions — PHP 8+, incompatible with the 7.3 floor.
- `cf7Shortcode` property — WordPress-specific.

## Archive

This repository is archived on GitHub. No further development will occur here.
Use `ksf_FA_FormBuilder` / `ksf_formbuilder` for all form builder work.
