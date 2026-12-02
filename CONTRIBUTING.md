---
---
[Home](README.md) › Contributing

# Contributing

Corrections, new records and leads are welcome from anyone. Everything here is held to the [standards](STANDARDS.md), and contributions are too.

## Open an issue

Pick a form on the [new issue](https://github.com/moremeep/on-the-record/issues/new/choose) page:

- **Correction**: something on a page is wrong, out of date or overstated. Say which page and which sentence, and link the source that shows it.
- **New source**: a record, filing, transcript or article that bears on a page.
- **Lead**: something worth looking into that has no source yet. Say where a record might be found.

Please include links. A claim without a source can still be a good lead, but it can't go on a page until a source is found.

## Send a pull request

1. Edit the page where the fact belongs. Don't add an "update" section; work the new material into the existing text, and replace anything it corrects.
2. Give every new fact a numbered note with a public link (see [Sources](STANDARDS.md#sources)).
3. Mark profile findings with a [label](STANDARDS.md#labels), and keep limits next to the finding.
4. Put a new finding under its theme in `findings/`, and work it into the File, profile or timeline it bears on. If you add a person, add a profile in `people/` with a one-line entry in [people/README.md](people/README.md).
5. Check that relative links between pages still work.

Small fixes (a date, a typo, a dead link) can go straight to a pull request.

## Layout

| Folder | What goes there |
|---|---|
| `files/<subject>/` | Deep dives, numbered in the order the series is read, with a README listing them |
| `findings/` | Everything on file about a subject, grouped by theme, each finding with its basis |
| `people/` | One profile per person |
| `timelines/` | One timeline per subject, in date order |
| `claims/` | Claims by and about each subject, checked against the record |
| `assets/<subject>/` | Images used by the pages, with their metadata removed |
| `open-questions.md` | Leads that are still open |

The [website](https://moremeep.github.io/on-the-record/) is built by GitHub Pages from these same markdown files on every push; `_layouts/default.html` and `assets/css/site.css` set its look.

## Images

Use images of documents only when the document itself is the point: a filing, a scan, a page. Crop to the passage, mark it if that helps, and remove the file's metadata before committing (for example `exiftool -all= file.png` or `magick file.png -strip file.png`). Give the image a caption line saying what and when it is.

<!-- nav -->
---

[Back to Home](README.md)
