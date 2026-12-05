# Experiment 20: Debugging and Validation Notes

Compared `baseline/experiment-20-initial.html` against `experiment-20.html`:
- Added missing `<!DOCTYPE html>`, `lang="en"`, UTF-8 charset, viewport meta, and favicon.
- Fixed invalid CSS (`colr` -> `color`, missing semicolon after `width`), enabled `box-sizing: border-box`, and replaced rigid `450px` floats with responsive CSS Grid.
- Closed unclosed `<h1>` and `<p>` tags and switched generic wrappers to semantic `<header>`, `<main>`, `<section>`, and `<footer>`.
- Fixed broken `#abotu` and `campus_view.html` links to valid `#about`, `#campus`, and `#timings` anchors.
- Added explicit `width`, `height`, `alt` attributes, and `.table-wrap` overflow handling.
