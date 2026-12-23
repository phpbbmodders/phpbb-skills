---
name: phpbb-core-bugfixes
description: "Investigate and fix phpBB core bugs across maintained branches with focused regressions, preserved legacy behavior, branch-specific source checks, and upstream-ready evidence. Event-only RFCs use the event-RFC skill. Use when reproducing or fixing a phpBB core bug, writing its regression test, porting the fix between 3.3.x and master, or preparing the tracker ticket and PR."
---

# phpBB Core Bug Fixes

Verify the reported trigger against current target-branch source and a minimal reproduction. Trace the complete request/service/storage/render/redirect path and permission checks before choosing the smallest fix. Attribute downstream warnings to their originating failure; a missing language key alone does not prove an entire phpBB upload is incomplete.

Record relevant branch differences and existing behavior. For persisted notification or configuration data, test both newly created and legacy records; new optional fields should not break older serialized data. Preserve identity/deduplication, parent IDs, forum/read permission resolution and unrelated notification types unless changing them is required.

Before opening the PR, reproduce the bug on a running board of each target branch and confirm the fix there, following the [phpbb-test-boards](../phpbb-test-boards/SKILL.md) workflow. A passing unit test or lint run does not replace that check.

Write focused regression coverage that fails on the original behavior and exercises the real phpBB class lifecycle. Test the supported PHP/database combinations required by the affected component. When a helper API differs between 3.3.x and master, implement the branch-specific fix instead of assuming a clean cherry-pick proves compatibility.

If the fix needs both 3.3.x and master, finish the `ticket/<id>` branch off 3.3.x first. Then create `ticket/<id>-master` off master, run `git merge --no-ff ticket/<id>` into it, resolve the conflicts by adapting the fix to master, and add any master-only commits on top. Never build the master branch separately: phpBB maintainers merge 3.3.x into master after every 3.3.x merge, and without your merge commit they have to resolve that conflict themselves (phpbb/phpbb#7106). After every new 3.3.x commit, merge it into the `-master` branch again; `git merge-base --is-ancestor origin/ticket/<id> origin/ticket/<id>-master` must pass before the pair is ready. If 3.3.x merges cleanly into master (the `check_merge_to_master` bot says Success), one PR is enough. Do not weaken ACLs, change schema, or broaden templates to avoid understanding a narrow route/identity bug. Inspect actual runtime redirects as well as generated board/email URLs when links are involved.

Use a verified tracker ticket and the repository's upstream workflow. For tracker affects-version fields, choose the appropriate upcoming unreleased version from the live tracker list rather than inventing a version from memory. Draft complete public text with the current required attribution and obtain the user's required approval before posting. Use a verified agent URL; never mechanically substitute an agent name into another vendor's URL.

After an authorized PR, attach and return its direct URL and reconcile live CI for the actual pushed commit. Report baseline failures, new failures and remaining limitations accurately. Event-only additions belong to the existing event-RFC-to-PR workflow rather than duplicating its procedure here.
