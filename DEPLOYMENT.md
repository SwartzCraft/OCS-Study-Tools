# Study module deployment

Use the branch, pull request, and GitHub Pages workflow in [MAINTAINING.md](./MAINTAINING.md). Keep module HTML files beside `index.html`.

## Military History

The default branch contains the consolidated History pages. For future changes, verify the following routes together.

| File | Release check |
| --- | --- |
| `history.html` | Opens both History tools and offers standalone HTML downloads. |
| `american-military-history.html` | Opens a chapter in each volume and renders the supplemental notes. |
| `military-history.html` | Reveal a flashcard, grade a multiple-choice selection, and start a test. Confirm the default length is 25, submit an attempt, filter missed items, and follow a chapter link. |
| `amh-retest-review.html` | The old address opens the move notice and links to Practice. |

## UCMJ

Open `ucmj-study-companion.html` from the Study Hub. Check the five sections, answer reveals, and source links. Open the standalone file offline and verify section navigation and answer reveals.

## OC Guide Chapter 9 starter package

1. Add `OCGuide.html` and `oc-guide-practice.html` on a topic branch. Keep the filename casing exactly as shown.
2. Update the existing OC Guide card in the current `index.html` to link to both pages. Use the card from the package if the home page has changed since the package was prepared.
3. Open the home page locally and check both routes. Reveal all three recitation answers. Submit the quiz with at least one missed answer, follow its review link, and start a new attempt. Repeat the quiz and review-link check with the two standalone files in the same folder offline.
4. After the pull request merges, check both routes on GitHub Pages. Move the OC Guide changelog entries from Unreleased to the release heading and move the module to Available now in the README with links to both pages.

Keep this repository-wide deployment guide when adding the OC Guide package. The package's own `DEPLOYMENT.md` contains its initial upload instructions.
