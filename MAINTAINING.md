# Maintaining OCS Study Tools

## Page names

Keep published filenames stable so existing bookmarks and links continue to work.

| Display name | Published filename | Purpose |
| --- | --- | --- |
| OCS Study Hub | `index.html` | Main subject menu |
| Military History | `history.html` | History menu and offline downloads |
| Military History Practice | `military-history.html` | Flashcards, multiple choice, and scored tests |
| American Military History Reading Companion | `american-military-history.html` | Volumes I and II, chapter notes, and review |
| Former AMH Retest Review | `amh-retest-review.html` | Move notice with links to the consolidated tools |
| UCMJ Study Companion | `ucmj-study-companion.html` | Foundational notes, short-answer checks, scenarios, and references |

The prepared OC Guide package uses `OCGuide.html` for the Companion and `oc-guide-practice.html` for Practice. Preserve the capital letters in `OCGuide.html` to match the existing hub URL.

Edit the working HTML, preview it locally, and commit the edited file under the same name. If an older offline copy is already on someone's device, they need to download the updated file.

## From issue to live site

1. Open a GitHub issue with the need, scope, and a short acceptance checklist. The issue list is the backlog.
2. Make the change on a branch and preview the affected pages locally. Use a commit message that says what changed.
3. Open a pull request against the Pages publishing branch. Reference the issue as `Refs #123` so it stays open through the live check. Review the diff and record your local checks in the pull request.
4. Merge and check the Pages deployment in Actions. Open the live site and verify the issue's acceptance criteria. For study changes, download the affected HTML and test it offline.
5. Record the outcome in the issue, then close it. Record candidate-facing changes in the changelog. Use an optional GitHub Release to mark a milestone or preserve a specific offline copy.

## Content and offline checks

- Keep stable section anchors and question IDs when correcting existing entries. If a question links to a Companion section, verify the link after changing either page.
- For OC Guide entries, record the edition, paragraph, and printed page. For UCMJ entries, keep the applicable source link with the explanation.
- Open standalone HTML directly in a desktop browser. Keep paired Companion and Practice files beside each other for relative review links.
- Verify the Study Hub links, answer reveals, scoring, and review links for the affected module. For Military History releases, also check the old Retest Review URL.

See [DEPLOYMENT.md](./DEPLOYMENT.md) for module release checks.
