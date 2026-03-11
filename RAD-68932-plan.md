# Plan: RAD-68932 - [BK] Migrate FigmaPatchSFNStatusFunction Lambda

## Scope Source (exclusive)
- Jira board: `RAD` board `3336` (active sprint)
- Ticket filter used: assigned to `dteixeira-ut` and in `To Do` category or `Ready To Start`
- Matching ticket(s): **RAD-68932** only
- This plan is based **only** on:
  - `RAD-68932` Description
  - `RAD-68932` Acceptance Criteria (`customfield_10209`)

## Ticket in Scope
- **RAD-68932** - `[BK] Migrate FigmaPatchSFNStatusFunction Lambda`

## Requirements to satisfy (from description + acceptance criteria)
1. Implement a TypeScript equivalent of `check_successful_run()` from `figma_processing.py`.
2. Preserve current Python business behavior for valid Step Function payloads.
3. Add defensive parsing for malformed nested Step Function payloads.
4. Treat invalid nested status data as failure, and avoid uncaught runtime shape errors.
5. Read `task_uuid` and `created_at` from top-level event.
6. Read optional `image_download_success_path`.
7. If `image_download_success_path` is missing:
   - `images_downloaded = false`
   - `success_path = false`
   - `status = "failed"`
8. If `image_download_success_path` is present:
   - Evaluate branch `0` as image download results.
   - Evaluate branch `1` as direct success-path result.
9. Set `images_downloaded = true` only when branch `0` is a valid array, each item has usable `status`, and no item has `status === "failed"`.
10. Set `success_path = true` only when branch `1` exists and has `status === "success"`.
11. Set overall `status = "success"` only when both `images_downloaded` and `success_path` are true.
12. In all other cases set overall `status = "failed"`.
13. Missing indexes, non-array branches, missing `status`, and invalid nested shapes must resolve to `"failed"` (not throw).
14. Validate `task_uuid` and `created_at` before downstream PATCH request.
15. If `task_uuid` or `created_at` is missing:
   - Do not send malformed PATCH request.
   - Log/report structured validation failure according to service logging conventions.
16. When top-level identifiers are valid, send PATCH equivalent to `ipf_engine.v1_patch_task_figma(...)`.
17. Outbound PATCH payload must include:
   - `created_at`
   - `status`
   - `images_downloaded`
   - `success_path`
18. Preserve existing downstream API contract, including expected `created_at` serialization format.
19. Return the event with computed `status` added/updated.
20. Add test coverage for:
   - parity cases (valid inputs)
   - safety cases (malformed inputs)
   - assertions on both returned event and outbound PATCH payload.

## Execution Plan (implementation sequence)
1. Locate current Lambda handler/function that corresponds to Figma patch Step Function status handling in the TypeScript codebase.
2. Add TypeScript function logic implementing all required status derivation rules above.
3. Add safe parsing guards around nested path traversal and branch extraction so malformed shapes return `"failed"` without runtime exceptions.
4. Add top-level identifier validation (`task_uuid`, `created_at`) before network patching.
5. Implement structured validation-failure logging path for missing required identifiers.
6. Ensure PATCH invocation is sent only when required identifiers are present.
7. Ensure PATCH payload contains exactly the required fields from criteria.
8. Preserve existing `created_at` serialization contract in the outgoing payload.
9. Ensure returned event always contains final computed `status`.
10. Implement/extend tests for:
    - valid parity with Python behavior
    - all malformed/defensive failure scenarios listed
    - missing required identifiers
    - outbound PATCH payload shape and values
    - returned event status field.

## Clarifications required from user (must be answered to remove ambiguity)
1. **Authoritative source path**: Which repository path/file is the source-of-truth TypeScript Lambda target for this migration?
2. **Logging convention**: What exact logger format/fields define a "structured validation failure" in this service?
3. **Missing identifiers behavior**: When `task_uuid` or `created_at` is missing, should the function only log-and-return failed status, or also raise/return a specific error contract?
4. **`created_at` format**: What exact serialization format must be preserved (example payload requested)?
5. **Nested payload schema**: Please provide canonical valid and malformed payload examples used by this Step Function to avoid interpretation drift.
6. **"usable status" definition**: Which exact status values are valid besides `"failed"` and `"success"` (if any), and how should unknown strings be handled?

## Out of scope
- Any behavior not explicitly required by RAD-68932 description or acceptance criteria.
- Any additional refactors or API changes not required to satisfy the listed criteria.
