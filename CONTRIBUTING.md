# Contributing to the docs

The docs describe how Thesis works for the people and agents who use it. A page states what the system does, so it must match the system; when the two disagree, the page is the one to fix.

## A page

Each page is `pages/<id>.md`: a header between `---` lines with `title`, `summary` (one sentence), and `updated` (the date it last changed, YYYY-MM-DD), then the body in Markdown. Add a new page to a group in `nav.yaml`, or it is not shown. Link to another page by its id: `[the checker](checking)`.

## How pages are written

- Plain, exact sentences, in American English. Say what happens and what is required; leave out praise, filler, and guesses about the future.
- One paragraph per line; never wrap lines by hand.
- Serial commas in every list of three or more.
- Numbers, commands, and limits exactly as the system has them: prices, intervals, rules, and endpoints are copied from the code, never from memory.
- Code, commands, file names, and endpoints in backticks; math in `$...$`.
- Tables for anything with more than two parallel facts; no decorative separators between facts.

## Proposing a change

Open an issue describing what is wrong or missing, with the page and what the system actually does. Changes land through the maintainers, and the site shows them at thsis.org/docs on its next deploy.
