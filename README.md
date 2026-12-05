# ISBD for Manifestation: demonstration

**This is a demonstration of a publishing workflow, not an official IFLA release.** The approved ISBD for Manifestation (ISBDM) is at [iflastandards.info/ISBDM](https://www.iflastandards.info/ISBDM/).

The demonstration shows how an IFLA review group could publish a standard from plain text files on GitHub: one source for the website, the PDF and the linked data. The text here is the approved text of ISBDM, September 2025, converted page by page and checked word for word against the approved site.

**Read it:** [iflastandards.github.io/demo-isbdm](https://iflastandards.github.io/demo-isbdm/)

## Comment on a page

Every page of the website ends with three links:

- **Source of this page** opens its text file here.
- **Comment on this page** opens a short form for an issue about that page. You need a free GitHub account. Comments are public.
- **Comment by email** opens an email about the page, for anyone without a GitHub account.

## What is here

- `docs/en/`: the text, one file per page. Files are named by codes (`P1038.md` is the element "has title proper"), so a file has the same name in every language.
- `images/`: the diagrams.
- `standard.yml`: settings for building the website.
- The built website is kept on the `gh-pages` branch, one folder per edition and language (`2025-09/en/`).

The text is drafted in a separate, private repository. This repository receives a copy of the text when it is released, or opened for global review.

## Licence

The text of ISBD for Manifestation is published under the [Creative Commons Attribution 4.0 International licence](https://creativecommons.org/licenses/by/4.0/), as on the approved site.
