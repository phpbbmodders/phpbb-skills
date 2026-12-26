---
name: phpbb-extension-releases
description: "Prepare, package, publish, and verify phpBB extension releases or explicitly requested rolling development refreshes using the shared release tools. Does not authorize a release from a merge alone. Use when asked to tag, package, publish, or refresh a dev release of an extension, run git-extensions.sh, or check a release ZIP's contents."
---

# phpBB Extension Releases

Establish the requested release type and project versioning policy. A merged PR or support-floor change does not imply release authorization. Preserve existing version strategy; do not refresh a rolling development build after every small merge unless requested.

Fetch and inspect the actual remote default branch and local divergence before packaging. Pin the exact source commit. Verify Composer version, enablement requirements, changelog, release notes and compatibility claims refer to the same candidate.

## Validate before the release pull request

Always do this before opening a release pull request, asking anyone to review it, or publishing. It applies to every release, however small the change.

1. Build the ZIP from the committed release branch with `git-extensions.sh --create`, extract it, and run the full [validation](../phpbb-extension-validation/SKILL.md) on the extracted files.
2. Fix every finding, `[valinfo]` ones included. Leave one open only when a fix would break existing boards or translations, or when the owner decides against it, and name it with the reason in the report and the pull request.
3. Run EPV on both phpBB branches, `php-lint.sh --strict` on every supported PHP version, the phpBB code sniffer and the extension's own tests.
4. Test the extracted ZIP with `db-matrix.sh` on every supported database, on each supported phpBB branch.
5. Test the upgrade from the version that is live in the Customisation Database:
   - Have user data in place, such as uploaded files with spaces, brackets or accents in their names.
   - Make the new version's folder read-only for the web server, as it often is after an FTP upload. The upgrade must work, and nothing may be written to the extension's own folder.
   - After an adoption or vendor change, also try to enable the old extension again, then the new one.
6. Compare the Customisation Database description with `composer.json`: phpBB and PHP versions, links, and no donation text. Add what must change to the release steps.
7. After any fix, rebuild the ZIP and repeat steps 1 to 6 until a pass needs no change. A later commit to the release branch starts this again.

Then show the owner the validation report and the pull request text. The pull request says what was tested on the final ZIP and what was not.

## Package and publish

Inspect the current `git-extensions.sh` from a [phpbb-release-tools](https://github.com/phpbbmodders/phpbb-release-tools) checkout and its help (it replaced `git-release-api.sh`). With `--remote` it packages GitHub's default-branch commit; without it, the pushed local HEAD with clean tracked files. Uncommitted local edits are never release contents. Run its `--release --dry-run` before an authorized release. Check the archive root, composer identity/version, expected runtime files, and `.gitattributes` export exclusions. Avoid accidentally excluding internal runtime files with broad filename filters.

For a new release, use the tool's existing-tag/release protections and draft/upload/verify/publish sequence. Replacing a published version or moving a rolling tag requires explicit authorization for that behavior; never turn a collision into an automatic overwrite. After an interrupted request, inspect live tag, draft/release, and assets before retrying to avoid duplication.

Verify the published tag resolves to the pinned commit, release notes match it, and the downloadable asset has the expected contents/hash. Report source push, PR merge, tag, release publication, and forum posting as separate actual states, with direct URLs for completed remote actions.

Prepare forum drafts through the development-topics workflow when requested: refresh the existing first post and add an update reply in the same topic. A published development build is not a CDB-validated release. Public draft approval and posting remain governed by the user's current rules.
