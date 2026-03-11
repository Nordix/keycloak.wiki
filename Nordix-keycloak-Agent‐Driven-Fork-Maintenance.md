# AGENTS.md

Purpose: provide deterministic instructions for AI agents automating Nordix/keycloak release maintenance based on upstream keycloak/keycloak releases.

Scope: this repository (`Nordix/keycloak`) only.

Upstream repository: https://github.com/keycloak/keycloak

Primary reference: https://github.com/Nordix/keycloak/wiki/Maintenance-instructions-for-fork

## 1) Mission

Maintain Nordix release tracks based on upstream Keycloak releases while preserving downstream-only patches and optionally adding urgent CVE cherry-picks.

## 2) Non-negotiable rules

1. Do not rewrite history on published Nordix release branches/tags.
2. Keep cherry-picks minimal and traceable (preserve commit messages where possible).
3. Resolve conflicts by preserving intended Nordix behavior while adapting to upstream changes.
4. Run at least compile + targeted regression tests before tagging.
5. Never publish a release tag until branch state is pushed and validated.
6. If any required input is missing (versions, SHAs, test profile), stop and ask.

## 3) Inputs required from release manager

- `UPSTREAM_VERSION` (example: `26.5.0`)
- `PREV_NORDIX_TAG` (example: `26.2.12-nordix-1`)
- `NEW_NORDIX_BRANCH` (default: `${UPSTREAM_VERSION}-nordix`)
- `NEW_NORDIX_TAG` (example: `${UPSTREAM_VERSION}-nordix-1`)
- `CVE_PICK_LIST` (optional list of commit SHAs)
- `JAVA_VERSION` (if version-specific; e.g. Temurin 17)

Tag naming rule:

- For a new upstream base, always start from `-nordix-1`.
- Only increment (`-nordix-2`, `-nordix-3`, ...) for additional Nordix-only patches on the same upstream base.

## 4) Standard workflow (agent must follow in order)

### A. Prepare remotes and tags

Remote conventions for this repo:

- `origin` = Nordix fork (`github.com/Nordix/keycloak`)
- `upstream` = upstream Keycloak (`github.com/keycloak/keycloak`)

```bash
git remote get-url upstream >/dev/null 2>&1 || git remote add upstream https://github.com/keycloak/keycloak.git
git fetch upstream --tags --force
git fetch origin --tags --force
```

Immediately mirror the upstream base tag into `origin` (early step, before branching/cherry-picks/release notes):

```bash
git rev-parse --verify "${UPSTREAM_VERSION}" >/dev/null 2>&1
git ls-remote --tags origin "${UPSTREAM_VERSION}"
# if missing on origin:
git push origin "refs/tags/${UPSTREAM_VERSION}:refs/tags/${UPSTREAM_VERSION}"
```

Notes:

- Force fetching tags is allowed in this workflow to handle moving tags (for example `nightly`).
- If only one conflicting tag fails and release tags are fetched, continue and explicitly fetch required release tags.

### B. Create new Nordix release branch from upstream

Preferred (when `upstream/${UPSTREAM_VERSION}` branch exists):

```bash
git checkout -B "${NEW_NORDIX_BRANCH}" "upstream/${UPSTREAM_VERSION}"
```

Fallback (when upstream is only available as tag):

```bash
git checkout -B "${NEW_NORDIX_BRANCH}" "${UPSTREAM_VERSION}"
```

### C. Discover downstream-only candidates from previous Nordix release

Use this as the baseline candidate list:

```bash
git log --oneline "upstream/${UPSTREAM_VERSION}..${PREV_NORDIX_TAG}"
```

Alternative (often clearer for mixed histories):

```bash
git log --cherry-pick --right-only --no-merges --oneline "upstream/${UPSTREAM_VERSION}...${PREV_NORDIX_TAG}"
```

If upstream base is tag-only in local repo, use tag name in the range instead of `upstream/${UPSTREAM_VERSION}`.

To isolate true Nordix-only commits from previous Nordix release based on prior upstream base:

```bash
git log --cherry-pick --right-only --no-merges --reverse --oneline "${PREV_UPSTREAM_VERSION}...${PREV_NORDIX_TAG}"
```

### D. Build ordered cherry-pick plan

1. Start with Nordix downstream commits ordered oldest -> newest.
2. Add explicit CVE picks (`CVE_PICK_LIST`) after/downstream as requested by release manager.
3. Remove commits that are already in upstream base or superseded.
4. Produce final `PICK_LIST` before applying.

For every downstream candidate commit, evaluate if already present in new upstream base before picking.
Use `git cherry -v <base> <source>` / `git log --cherry-pick` and linked upstream PRs for decision.

#### Cherry-pick source strategy: same minor vs new major/minor

Choose the cherry-pick source based on how far the new upstream base is from the previous Nordix base:

**Same upstream minor line** (example: `26.2.13` → `26.2.14`):

- Prefer cherry-picking directly from the previous Nordix release tag (e.g. `26.2.13-nordix-1`).
- The code is close to the new upstream base, conflict resolutions from the previous release carry forward cleanly.

**New upstream minor or major** (example: `26.2.14` → `26.5.0`):

- Prefer cherry-picking directly from the upstream PR commits (linked in the carry list `Upstream PR URL` column) rather than from the previous Nordix downstream commits.
- Reason: the upstream PR commits are rebased against a codebase much closer to the new upstream base, producing fewer conflicts and cleaner history than re-applying Nordix-specific backport commits that were themselves conflict-resolved against an older base.
- Use the `Upstream PR URL` column in the carry list to find the upstream merge commit SHA, then pick that.
- **Before using an upstream PR commit, verify it meets one of these two conditions:**
  1. **Merged into `upstream/main`** — preferred; commit is reachable from main:
     ```bash
     git merge-base --is-ancestor <upstream-pr-sha> upstream/main && echo "merged" || echo "NOT merged"
     ```
  2. **Not yet merged, but cleanly rebased** — acceptable if the PR branch has no merge conflicts and is up to date with its base; inspect with:
     ```bash
     git log --oneline --merges <upstream-pr-sha>  # should show no merge commits
     git show --stat <upstream-pr-sha>             # inspect the tip commit
     ```
- If the PR is not merged and is in a conflicted or unrebased state, **stop and ask the release manager** for confirmation on which commit to use before proceeding.
- Fall back to the Nordix downstream SHA only if the upstream PR commit is not available, not cleanly merged or rebased, or produces worse conflicts.

After evaluating, update the downstream carry list in this file:

- Keep entries that are still missing from upstream base and must be carried forward.
- Remove entries that are already present in the new upstream base.
- Keep the list ordered oldest -> newest for cherry-picking.

### E. Apply cherry-picks

Use the SHA source determined in §D (upstream PR commit vs previous Nordix commit) for each entry.

For each SHA in `PICK_LIST`:

```bash
git cherry-pick <sha>
```

On conflict, follow the full conflict resolution playbook in §13. Summary:

```bash
# resolve conflicting files manually, then:
git add <resolved-files>
git rm <files-to-remove>   # only when resolution requires deletion
git cherry-pick --continue
```

If a commit is not needed because equivalent fix is in upstream, skip with rationale:

```bash
git cherry-pick --skip
```

Do not continue to next pick until the current cherry-pick is fully resolved or skipped with explicit rationale.

### F. Set JDK and validate

If required by release line:

```bash
sdk use java 17.x.y-tem
```

Minimum compile gate:

```bash
./mvnw clean install -DskipExamples -DskipTests
```

Targeted regression tests from Nordix maintenance guide:

```bash
# LDAP federation + LDAP password policy tests
./mvnw test -Pauth-server-quarkus -pl testsuite/integration-arquillian/tests/base -Dkeycloak.logging.level=debug -Dtest=org.keycloak.testsuite.federation.ldap.**
./mvnw test -Pauth-server-quarkus -pl testsuite/integration-arquillian/tests/base -Dkeycloak.logging.level=debug -Dtest=org.keycloak.testsuite.federation.ldap.UserFederationLdapConnectionTest

# keystore reload unit test
./mvnw test -Pauth-server-quarkus -Dtest=org.keycloak.keystore.TestReloadingKeystore

# Vault SPI e2e test
./mvnw test -f tests/pom.xml -Dtest=ClientVaultTest
```

### G. Push branch and create tag

```bash
git push origin "${NEW_NORDIX_BRANCH}"
git tag -a "${NEW_NORDIX_TAG}" -m "Nordix Keycloak ${UPSTREAM_VERSION} source release"
git push origin "${NEW_NORDIX_TAG}"
```

Release notes compare link rule:

- Preferred for new upstream-base Nordix release: `https://github.com/Nordix/keycloak/compare/${UPSTREAM_VERSION}...${NEW_NORDIX_TAG}`
- Fallback only if upstream tag cannot be published to origin: compare from previous Nordix tag.

### H. Publish GitHub release

- URL: https://github.com/Nordix/keycloak/releases/new
- Tag: `${NEW_NORDIX_TAG}`
- Target: `${NEW_NORDIX_BRANCH}`
- Use generated release notes and include compare link context.

Create a release notes file first (using §12 template as baseline):

```bash
cat > "release-notes-${NEW_NORDIX_TAG}.md" <<EOF
This release is based on upstream [Keycloak ${UPSTREAM_VERSION}](https://github.com/keycloak/keycloak/releases/tag/${UPSTREAM_VERSION}).
It is a patch release on top of upstream ${UPSTREAM_VERSION} with additional Nordix-specific enhancements and downstream fixes that are not included upstream.

## What's Changed Compared to Upstream ${UPSTREAM_VERSION}

* **Nordix-specific enhancements**
   * <fill from final PICK_LIST; include CVE prefixes only when explicitly evidenced>

**Full Changelog**: https://github.com/Nordix/keycloak/compare/${UPSTREAM_VERSION}...${NEW_NORDIX_TAG}

##  Documentation

### LDAP Client Certificate Authentication

<retain/update content as applicable>

### LDAP Password Policy

<retain/update content as applicable>

### Vault SPI Support for OIDC Client Secrets

<retain/update content as applicable>
EOF
```

Preferred automated path (when `gh` is authenticated):

```bash
gh auth status
gh release create "${NEW_NORDIX_TAG}" \
   --repo Nordix/keycloak \
   --target "${NEW_NORDIX_BRANCH}" \
   --title "${NEW_NORDIX_TAG}" \
   --notes-file "release-notes-${NEW_NORDIX_TAG}.md"
```

If you want GitHub to generate notes automatically as a baseline, use:

```bash
gh release create "${NEW_NORDIX_TAG}" \
   --repo Nordix/keycloak \
   --target "${NEW_NORDIX_BRANCH}" \
   --title "${NEW_NORDIX_TAG}" \
   --generate-notes
```

Then refine/update the notes in place:

```bash
gh release edit "${NEW_NORDIX_TAG}" \
   --repo Nordix/keycloak \
   --notes-file "release-notes-${NEW_NORDIX_TAG}.md"
```

## 5) Agent output contract

At the end, the agent must provide:

1. Inputs used (`UPSTREAM_VERSION`, previous tag, new branch/tag).
2. Final ordered cherry-picked commit list.
3. Any conflicts encountered + how each was resolved.
4. Test commands run + pass/fail summary.
5. Final pushed refs and release URL.
6. Explicit list of skipped commits with rationale.

## 6) Safety checks before release tag

Run all checks and stop on failure:

```bash
git status --porcelain
# must be clean

git log --oneline --decorate -n 30
# verify expected picks are present

git rev-parse --verify "${NEW_NORDIX_TAG}" >/dev/null 2>&1 && echo "tag exists"
# if already exists, stop and ask release manager
```

## 7) Fast template for future runs

Replace placeholders and execute in sequence:

```bash
export UPSTREAM_VERSION="26.5.0"
export PREV_NORDIX_TAG="26.2.12-nordix-1"
export NEW_NORDIX_BRANCH="${UPSTREAM_VERSION}-nordix"
export NEW_NORDIX_TAG="${UPSTREAM_VERSION}-nordix-1"

# remotes
git remote get-url upstream >/dev/null 2>&1 || git remote add upstream https://github.com/keycloak/keycloak.git
git fetch upstream --tags && git fetch origin --tags

# mirror upstream base tag to origin early (for compare links)
git ls-remote --tags origin "${UPSTREAM_VERSION}" || true
git push origin "refs/tags/${UPSTREAM_VERSION}:refs/tags/${UPSTREAM_VERSION}"

# branch from upstream
git checkout -B "${NEW_NORDIX_BRANCH}" "upstream/${UPSTREAM_VERSION}"

# inspect downstream-only commits from previous release
git log --cherry-pick --right-only --no-merges --oneline "upstream/${UPSTREAM_VERSION}...${PREV_NORDIX_TAG}"

# cherry-pick selected SHAs in oldest->newest order
# git cherry-pick <sha1> <sha2> ...

# validate
./mvnw clean install -DskipExamples -DskipTests

# push + tag
git push origin "${NEW_NORDIX_BRANCH}"
git tag -a "${NEW_NORDIX_TAG}" -m "Nordix Keycloak ${UPSTREAM_VERSION} source release"
git push origin "${NEW_NORDIX_TAG}"

# create release notes file (template in §12)
cat > "release-notes-${NEW_NORDIX_TAG}.md" <<EOF
This release is based on upstream [Keycloak ${UPSTREAM_VERSION}](https://github.com/keycloak/keycloak/releases/tag/${UPSTREAM_VERSION}).
It is a patch release on top of upstream ${UPSTREAM_VERSION} with additional Nordix-specific enhancements and downstream fixes that are not included upstream.

## What's Changed Compared to Upstream ${UPSTREAM_VERSION}

* **Nordix-specific enhancements**
   * <fill from final PICK_LIST; include CVE prefixes only when explicitly evidenced>

**Full Changelog**: https://github.com/Nordix/keycloak/compare/${UPSTREAM_VERSION}...${NEW_NORDIX_TAG}

##  Documentation

### LDAP Client Certificate Authentication

<retain/update content as applicable>

### LDAP Password Policy

<retain/update content as applicable>

### Vault SPI Support for OIDC Client Secrets

<retain/update content as applicable>
EOF

# publish release notes (requires gh auth)
gh auth status
gh release create "${NEW_NORDIX_TAG}" \
   --repo Nordix/keycloak \
   --target "${NEW_NORDIX_BRANCH}" \
   --title "${NEW_NORDIX_TAG}" \
   --notes-file "release-notes-${NEW_NORDIX_TAG}.md"

```

## 8) Escalation conditions (agent must stop and ask)

- Ambiguous or missing commit list for downstream-only changes.
- CVE requested but exact SHA(s) are missing or ambiguous.
- CVE patch alternatives exist and applicability is unclear.
- Test failures that may be unrelated to picked commits.
- Release tag already exists or points to unexpected commit.
- Upstream branch/tag naming mismatch (`upstream/${UPSTREAM_VERSION}` absent).
- `gh auth status` fails or release creation/edit via `gh release` fails.

## 9) Upstream PR link matrix (maintain every release)

Maintain a mapping table for downstream commits so future releases can quickly check if a commit is already merged upstream.

Recommended columns:

- `Downstream SHA`
- `Description`
- `Upstream PR URL`
- `Upstream merge commit/tag`
- `Action for current release` (`pick` / `skip`)
- `Reason`

This can be kept in release notes draft, issue comment, or a release tracking document referenced by the release manager.

### Current downstream carry list (from `26.2.14-nordix-1`)

Use this as the starting baggage list for the next release. Evaluate each row against the new upstream base and prune rows that are already upstream.

| Downstream SHA | Description | Upstream PR URL | Default action for next release |
|---|---|---|---|
| `eabb7f6240` | uplift for keycloak patches | N/A (no direct PR mapped in release note) | evaluate, then pick if still missing |
| `21dfd3e26d` | Refactored StartTLS with LDAP. | https://github.com/keycloak/keycloak/pull/7365 | evaluate, then pick if still missing |
| `5c0ce696a0` | Add limited support for LDAP password policy control | https://github.com/keycloak/keycloak/pull/15253 | evaluate, then pick if still missing |
| `39396a2f5c` | [OID4VCI] Fix creation of clientScopes with protocol oid4vc | https://github.com/keycloak/keycloak/pull/39556 | evaluate, then pick if still missing |
| `817c8a5473` | Revert "Enable LDAP connection pool by default when using the Admin UI" | https://github.com/keycloak/keycloak/pull/35853 | evaluate, then pick if still missing |
| `2ae2a78e93` | Look up client secret from vault spi | https://github.com/keycloak/keycloak/pull/39650 | evaluate, then pick if still missing |
| `c7f53b8469` | Filter invalid resources and scopes when processing entries from the cache | https://github.com/keycloak/keycloak/pull/43126 | evaluate, then pick if still missing |
| `6c6e2b407d` | Check if requested user is enabled for impersonation in TE v1 | https://github.com/keycloak/keycloak/pull/45651 | evaluate, then pick if still missing |
| `63afec2b5c` | Prevent NPE when evaluating policies and policy is deleted | https://github.com/keycloak/keycloak/pull/45563 | evaluate, then pick if still missing |
| `01475b549d` | Backport keycloak#45427 unmanaged attributes to not allow writing when only admin can view policy is enabled | https://github.com/keycloak/keycloak/pull/45427 | evaluate, then pick if still missing |

Maintenance rule for every new Nordix release:

1. Start from this list.
2. Check each entry against new upstream base.
3. Cherry-pick all entries still missing upstream (oldest -> newest).
4. Remove from this list any entry that is now upstream.

### Evaluation command template (pick vs skip)

Use this mini-loop for each `Downstream SHA` in the carry list:

```bash
# Example inputs
export BASE="26.2.14"
export SHA="21dfd3e26d"

# 1) Check if patch-equivalent change is already in base
git log --cherry-pick --right-only --no-merges --oneline "${BASE}...${SHA}"

# 2) Inspect commit and decide
git show --stat --oneline "${SHA}"
```

Decision rule:

- If equivalent change is already in base, mark row as `skip` with reason.
- If still missing, keep row as `pick` and include in ordered `PICK_LIST`.

## 10) Notes

- Prefer cherry-picking upstream PR commits directly when downstream commits were rebased and traceability is better.
- Keep release process source-only (no version bumping or artifact publishing from this flow unless explicitly requested).
- External reference (supplementary): https://github.com/tsaarni/agent-skills/blob/main/skills/keycloak-nordix-release/SKILL.md

## 11) Release notes convention (CVE labels)

When generating Nordix release notes under "Nordix-specific enhancements":

- Prefix entries with CVE IDs when the cherry-picked commit is mapped to a CVE/GHSA-backed upstream issue/PR.
- Use format: `[CVE-YYYY-NNNNN]` at the beginning of the bullet title.
- Do not infer CVE IDs from assumptions; only include CVE IDs that are explicitly evidenced in upstream issue/PR/advisory references.
- If no explicit CVE mapping exists for a cherry-picked commit, keep the bullet without a CVE prefix.

### CVE fix discovery workflow (when CVE is provided, SHA missing)

Use this order and keep evidence links in your notes:

1. GitHub advisory lookup by CVE

```bash
gh api "advisories?cve_id=${CVE_ID}"
```

2. Search upstream history by CVE id

```bash
git --no-pager log --all --oneline --grep="${CVE_ID}" upstream/main
```

3. Check upstream release notes for the relevant release line

```bash
gh release view "${UPSTREAM_VERSION}" --repo keycloak/keycloak
```

4. If still ambiguous, search by vulnerability keywords derived from advisory text

```bash
git --no-pager log --all --oneline --grep="<keyword-from-cve-description>" upstream/main
```

Decision requirements:

- Always inspect chosen commit before picking: `git show --stat --oneline <sha>`.
- Prefer the minimal upstream fix commit(s) over broad PR ranges when possible.
- If multiple candidate commits exist and applicability is unclear, stop and ask release manager.

## 12) Release notes template (default for future releases)

Use the current Nordix release note format as the default baseline (same section order and style):

```markdown
This release is based on upstream [Keycloak ${UPSTREAM_VERSION}](https://github.com/keycloak/keycloak/releases/tag/${UPSTREAM_VERSION}).
It is a patch release on top of upstream ${UPSTREAM_VERSION} with additional Nordix-specific enhancements and downstream fixes that are not included upstream.

## What's Changed Compared to Upstream ${UPSTREAM_VERSION}

* **Nordix-specific enhancements**
	* [CVE-YYYY-NNNNN] Example security fix title. [keycloak#NNNNN](https://github.com/keycloak/keycloak/pull/NNNNN)
	* Example non-CVE fix title. [keycloak#NNNNN](https://github.com/keycloak/keycloak/pull/NNNNN)

**Full Changelog**: https://github.com/Nordix/keycloak/compare/${UPSTREAM_VERSION}...${NEW_NORDIX_TAG}

##  Documentation

### LDAP Client Certificate Authentication

<retain/update content as applicable>

### LDAP Password Policy

<retain/update content as applicable>

### Vault SPI Support for OIDC Client Secrets

<retain/update content as applicable>
```

Template usage rules:

- Keep heading/order consistent with the template above.
- Replace placeholders only (`${UPSTREAM_VERSION}`, `${NEW_NORDIX_TAG}`, PR numbers, CVE IDs, titles).
- Keep documentation section text unchanged unless a release manager explicitly asks to revise it.
- Keep CVE prefixes only for entries with explicit CVE/GHSA evidence.

Reference example (published):

- https://github.com/Nordix/keycloak/releases/tag/26.2.14-nordix-1

## 13) Cherry-pick conflict resolution playbook

Use this playbook whenever cherry-picking fails:

1. First attempt with default cherry-pick; if conflict is expected and mostly textual, you may retry with ort strategy:

```bash
git cherry-pick <sha>
# optional retry path (after abort):
git cherry-pick -X ort <sha>
```

2. Conflict handling rules:

- Preserve security-fix intent intact (never dilute the vulnerability fix logic).
- Merge both sides when possible: keep incoming fix logic + retain valid Nordix/head adaptations.
- For delete/modify conflicts, decide explicitly whether deleted file should stay deleted or be restored for the fix.

3. Finish each conflict deterministically:

```bash
git add <resolved-files>
git rm <files-to-remove>   # only when resolution requires deletion
git cherry-pick --continue
```

4. If incoming fix is already equivalent in base, skip with rationale:

```bash
git cherry-pick --skip
```

5. Record conflict summary in release output contract:

- Files conflicted
- Resolution decision per file
- Why security behavior is preserved
