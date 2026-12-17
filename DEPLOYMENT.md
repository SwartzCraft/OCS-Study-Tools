# Military History consolidation

This is a standby GitHub Pages release for OCS Study Tools. The current public files stay in place until you deploy this package.

## Upload

1. Extract this archive. In a new branch (for example, `history/companion-practice-merge`), upload the four HTML files to the same repository folder as the current History files. Upload the extracted HTML files, not the ZIP.
2. Keep your current `index.html`. Its Military History link should still point to `./history.html`. If its description still mentions “POI Study,” change just that text to: “Open the Reading Companion and Military History Practice.” If desired, add the new independent-study footer to the index without replacing your other edits.
3. Open one pull request with all four files. Suggested title: **Consolidate Military History companion and practice**. In `CHANGELOG.md` under Unreleased, you can use: “Merged Military History review material into the Reading Companion and Military History Practice, with 25-question tests and chapter review links.”
4. Run the checks below, merge when ready, and verify the published History landing page and old Retest Review link.

| File | What changes |
| --- | --- |
| `history.html` | The History landing page offers the Reading Companion and Military History Practice. |
| `american-military-history.html` | The companion keeps both volumes and adds 197 supplemental notes by chapter. Existing chapter review, Recall & Compare, and Common Mix-Ups remain available. |
| `military-history.html` | The existing study URL becomes Military History Practice. It has flashcards, instant feedback, and a 25-question default test. |
| `amh-retest-review.html` | The old URL becomes a move notice with links to the new tools. |

## Before and after the merge

- From the main hub, open History and verify both study tools open. Confirm the old Retest Review URL links to Practice.
- In Practice, reveal a card, grade a multiple-choice answer, and start a Practice Test. Check that 25 is selected by default and that Both Review Guides and All Questions are available.
- Submit a completed short test, filter to missed questions, and follow a chapter link. The practice results should stay open in their original tab.
- For offline use, put both study HTML files in the same folder and open them in a desktop browser. Internet access is only needed for the hosted site.

## Add and maintain content

Each tool starts with a START HERE comment. Search for EDIT COMPANION DATA or EDIT PRACTICE DATA to find the editable data, sample rows, field definitions, and comma rules. For a correction, keep the existing item ID. For a new chapter, use the same section ID in both files. For a new question, add a single row under questions, open the file, filter to its section and bank, and test the answer and chapter link.

The public footer reads: “Independent study aid for Officer Candidate School. Not an official assessment.”
