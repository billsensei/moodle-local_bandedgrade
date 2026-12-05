# Changes in the latest version

What changed or was added since the previous version of `local_bandedgrade`. The full history is in [changelog.md](changelog.md).

## 0.10.4, 2026-12-06

Marketplace summary: Band colours in the grader and Results reports now stay visible when Page Options or a similar tool sets its own colours.

- Fix. The band colours in the grader report and in the quiz's Grades and Responses reports are no longer lost when a display tool such as the Page Options (Accessibility) block turns on a colour theme (Cream, Blue, High contrast, Dark). Those themes force the colour of every table cell with `!important`, which beat the plugin's colours. The cell colours (the teacher's band colours and the percentage colours) and the text colour chosen for them are now `!important` too, so the cell keeps its colour and readable dark or white text. Tested with all four themes and with text size 150%. Text size already worked.
- Release. The Moodle Marketplace keeps only the first 128 characters of the release notes, so v0.10.3 showed a cut-off sentence. `moodle-release.yml` now sends the one line of `CHANGES.md` that starts with `Marketplace summary: ` (at most 128 characters) and stops with an error if it is missing or too long. Add that line with every version.
