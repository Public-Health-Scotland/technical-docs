# Contributing to the PHS Data Science Knowledge Base

Firstly, thanks for taking the time to check out this guide and thinking about contributing!

The following is a set of guidelines for contributing to PHS technical documentation. As the back-end to the [PHS Data Science Knowledge Base documentation page](https://kb.publichealthscotland.scot/docs/), there are specific requirements to ensure that the documentation is consistent and accessible.

#### Table Of Contents

[Code of Conduct](#code-of-conduct)

[I just have a question!](#i-just-have-a-question)

[Documentation Structure](#documentation-structure)

* [Document details](#document-details)
* [Courses and resources](#courses-and-resources)

[How Can I Contribute?](#how-can-i-contribute)

* [Reporting Bugs](#reporting-bugs)
* [Requesting New Content](#requesting-new-content)
* [Pull Requests](#pull-requests)
* [Style Guides](#style-guides)

[Content checks](#content-checks)

## Code of Conduct

This project and everyone participating in it are governed by the [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behaviour to [phs.datascience@phs.scot](mailto:phs.datascience@phs.scot).

## I just have a question!

> **Note:** Please don't file an issue to ask a question. You'll get faster results by using the resources below.

Whether your question is about the resources available or something about new content, the Data Science team will be able to help. A good place to start will be the [R User Group on Teams](https://teams.microsoft.com/l/team/19%3ae9f55a12b7d94ef49877ff455a07f035%40thread.tacv2/conversations?groupId=ec4250f9-b70a-4f32-9372-a232ccb4f713&tenantId=10efe0bd-a030-4bca-809c-b5e6745e499a) or email the [Data Science team](mailto:phs.datascience@phs.scot).

## Documentation Structure

This repo forms the back-end for the [PHS Data Science Knowledge Base documentation page](https://kb.publichealthscotland.scot/docs/). This requires a specific structure, which is outlined below, see also the [Markdown Style Guide](#markdown-style-guide) below.

### Folders / Directories

All directories need to be on a single level, with no sub-directories. Currently, the following directories are used:

* *Posit Infrastructure* - all specific content related to the Posit infrastructure, including Workbench and Package Manager.
* *Python* - content for Python within PHS.
* *R* - content for R within PHS.
* *Version Control* - content for version control within PHS.
* *Positron* - content for Positron within PHS.
* *Information Sharing* - content for information requests and sharing information.
* *Glossary* - used to host the Data Science glossary, should not be added to.

### Files

Files created should be a `.md` file within a directory, with the following considerations:

* *File name* should be human readable, in sentence case, with spaces. The page's web address comes from the name, so renaming a file breaks links to it. The title shown on the site is the document's first heading.
  * Where the document is a step-by-step set of instructions that are universal, the file name should start with "How to ".
  * Where the document is a recommended practice, the file name should start with "Recommended ".
* *File structure* should follow standard markdown linting rules.
* *The purpose* of the document should be set out first, identifying what the document is for and what it covers.
* *Content of the document* should be written in a way that is accessible to all users, with no jargon or technical terms. Where possible, links to other documents should be used to explain concepts. If suitable, documentation to learn about concepts can be developed separately from instructions to perform a task.
* *Within-repo links* should be relative to the root of the repo. For example, a link to the `Posit Infrastructure` directory would be `[Posit Infrastructure](/Posit%20Infrastructure)`.
* *External links* should be absolute links, with the full URL. For example, a link to the Public Health Scotland website would be `[Public Health Scotland](https://publichealthscotland.scot)`.

### Document details

A doc can start with a few details between two `---` lines. They're all optional, and a new doc can start from the [document template](.github/DOC_TEMPLATE.md).

```yaml
---
title: How to Access Posit Workbench
description: Request an account and sign in for the first time.
order: 1
author: your-github-username
last_reviewed: 2026-11-23
review_interval: 12
---
```

* *title* replaces the doc's first heading as its name in the navigation.
* *description* is a sentence about the doc, shown in its section's list and to search engines.
* *order* sets the doc's position in its section, lowest first. Docs without one follow, in alphabetical order. Use this instead of numbers in file names.
* *author* is the GitHub username of the person who wrote the doc.
* *last_reviewed* is the date someone last checked the whole doc was still accurate, written as `YYYY-MM-DD`.
* *review_interval* is how many months the doc stays current after a review, from 1 to 36. Docs are due for review after 12 months if this isn't set.

### Courses and resources

Each course on the site's Develop pages is a YAML file in `.courses`, and each textbook or guide is one in `.resources`. Some file browsers hide folders that start with a dot, but GitHub always shows them.

* *To add one*, copy `_template.yml` in the same folder and fill it in. The template explains every field. Name the file in lower case with hyphens, for example `data-cleaning-in-r.yml`.
* *The file name is the web address*, such as `/develop/data-cleaning-in-r/`. Renaming a course's file breaks links to it, and courses that list it in `prereqs` need the new name.
* *To put a course on a pathway*, set its `level` to 1, 2 or 3 and include an `r`, `python` or `git` tag.
* *To open or close bookings* for an in-person course, set `bookings` to `open` or `closed`. An open course needs a `booking` link.
* *An online course with no `online` link* is shown as "Coming soon".
* *To remove one*, delete its file, and remove its name from other courses' `prereqs`.

Put text that contains a colon followed by a space in quotes, and indent with spaces rather than tabs.

The check on pull requests doesn't read these files yet. A file with a mistake is left off the site, so after merging, look for your change on the [Develop pages](https://kb.publichealthscotland.scot/develop/). To check it first, in a checkout of [knowledge-base](https://github.com/Public-Health-Scotland/knowledge-base) next to this one, run:

```bash
npm install
npm run catalogue:check -- --dir ../technical-docs
```

## How Can I Contribute?

### Reporting Bugs

This section guides you through submitting a bug report. Bugs in this context are likely to include everything from typos, to false or misleading content as part of documentation. Following the guidelines set out here helps understand your report, reproduce the behaviour, and find related reports.

Before creating bug reports, please check [this list](#before-submitting-a-bug-report) as you might find out that you don't need to create one. When you are creating a bug report, please [include as many details as possible](#how-do-i-submit-a-good-bug-report). Fill out [the required template](https://github.com/Public-Health-Scotland/technical-docs/issues/new/choose), the information it asks for helps us resolve issues faster.

> **Note:** If you find a **Closed** issue that seems like it is the same thing that you're experiencing, open a new issue and include a link to the original issue in the body of your new one.

#### Before Submitting A Bug Report

* **Perform a cursory search of [current issues](https://github.com/Public-Health-Scotland/technical-docs/issues)** to see if the problem has already been reported. If it has **and the issue is still open**, add a comment to the existing issue instead of opening a new one.

#### How Do I Submit A (Good) Bug Report?

Bugs are tracked as [GitHub issues](https://guides.github.com/features/issues/). After you've determined a bug exists, use the appropriate template to [create an issue](https://github.com/Public-Health-Scotland/technical-docs/issues/new/choose).

The templates should prompt for relevant information. In addition, ensure you provide a clear and descriptive title, leaving the initial placeholder of "BUG" or "REQ".

### Requesting New Content

This section guides you through submitting a request, including completely new documentation and minor improvements to existing functionality. Following these guidelines helps maintainers and the community understand your suggestion and find related suggestions.

Before creating enhancement suggestions, please check [this list](#before-submitting-a-suggestion) as you might find out that you don't need to create one. When you are creating an enhancement suggestion, please [include as many details as possible](#how-do-i-submit-a-good-enhancement-suggestion). Then, fill in the appropriate template by [submitting an issue](https://github.com/Public-Health-Scotland/technical-docs/issues/new/choose).

#### Before Submitting a Suggestion

* **Perform a [cursory search](https://github.com/Public-Health-Scotland/technical-docs/issues)** to see if the enhancement has already been suggested. If it has, add a comment to the existing issue instead of opening a new one.

#### How Do I Submit A (Good) Enhancement Suggestion?

Enhancement suggestions are tracked as [GitHub issues](https://guides.github.com/features/issues/). When you have an enhancement suggestion, create an issue and follow the template prompts to provide as much detail as possible. If you're planning on submitting a pull request, you can be slightly less verbose in the description of what you'd like. You can then follow the [Pull Request Guidelines](#pull-requests) below.

### Pull Requests

The process described here has several goals:

* Maintain quality
* Fix problems that are important to users
* Engage the community in working toward the best possible documentation
* Enable a sustainable system for maintainers to review contributions

Please follow these steps to have your contribution considered by the maintainers / reviewers (the [Data Science team](mailto:phs.datascience@phs.scot)):

1. Follow all instructions in the template, this will auto-populate when you open a Pull Request.
2. Follow the [style guides](#style-guides)
3. On the pull request, set the [Data Science Team](https://github.com/orgs/Public-Health-Scotland/teams/data-science) as reviewer.  
   **Note:** setting the reviewers would only be possible if you are a member of the [All PHS Team](https://github.com/orgs/Public-Health-Scotland/teams/all-phs). If you are not a member of that team, please request to join with the button in the top-right corner of the [team's page](https://github.com/orgs/Public-Health-Scotland/teams/all-phs).

While the prerequisites above must be satisfied prior to having your pull request reviewed, the reviewer(s) may ask you to complete additional design work, tests, or other changes before your pull request can be ultimately accepted.

## Style Guides

### Git Style Guide

See the [PHS GitHub Guidance](Version%20Control/GitHub%20Guidance.md) for the full guidance document, some main points are highlighted here:

#### Commits

* use the present tense ("Add feature" not "Added feature")
* use the imperative mood ("Move cursor to..." not "Moves cursor to...")
* are limited to 72 characters or less

#### Branches

* are named in lowercase, with hyphens between words, referencing the issue they are targeting
* short-lived for specific issues, and deleted once merged

### Markdown Style Guide

#### Headings

* use `#` for the main heading, `##` for sub-headings, and so on, this should be incremental

#### Lists

* use either `-` or `*` for unordered lists, do not mix
* use `1.` (and so on) for ordered lists

#### Links

* use relative links where possible, for example `[Posit Infrastructure](/Posit%20Infrastructure)`
* external links should be absolute, for example `[Public Health Scotland](https://publichealthscotland.scot)`, do not leave bare URLs

#### Callouts

* to highlight a note or warning, start a quote with its type on a line of its own. The site shows it with its label, as GitHub does:

  ```markdown
  > [!WARNING]
  > Never commit passwords or other secrets.
  ```

* the types are `[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]` and `[!CAUTION]`

#### Images

* use relative links where possible, for example `![Posit Infrastructure](/Posit%20Infrastructure/posit-infrastructure.png)`

## Content checks

Every pull request is checked automatically. A comment on the pull request says what was found, and is updated each time you push a change. Problems also appear beside the lines they refer to under **Files changed**.

### Must fix

These break the site or stop someone using a page, so they need fixing before the pull request is merged.

#### KB001 Same web address

Each page needs its own web address, so only one of them could be published. Rename one of the files or folders so their names differ by more than punctuation or capital letters.

#### KB002 No web address

Web addresses are made from the letters and numbers in a name, and this name has none. Rename the file or folder to include some words.

#### KB003 Broken link

Readers following the link get a missing page or a missing image. Check the spelling and capital letters of the file name. Links between docs start from the top of the repository, e.g. `/R/R%20Style%20Guide.md`.

#### KB004 Document details can't be used

The details between the `---` lines at the top of a doc set its title, order and review date. Write each detail as `name: value` on its own line, e.g. `last_reviewed: 2026-11-01`. See "Document details" in this guide.

#### KB005 Image has no description

People using screen readers hear nothing for an image without a description (alt text). Describe what the image shows inside the square brackets, e.g. `![Posit Workbench new session dialog](new-session.png)`.

#### KB006 Character not allowed in a file name

Windows doesn't allow `?`, `:`, `*`, `"`, `<`, `>`, `|` or `\` in file names, so anyone working on a Windows laptop can't download the docs with Git. `#` and `%` are allowed on Windows, but links to the file have to write them as `%23` and `%25`, which is easy to get wrong. Spaces at the start or end of a name are dropped on Windows. Remove the character or use a word instead, e.g. `What is Positron.md` rather than `What is Positron?.md`. The site's web address is made from the words in the name, so it doesn't change.

### Suggestions

These make docs easier to read and use. They never stop a pull request being merged.

#### KB010 Code block has no language

Naming the language shows the code with the right highlighting. Add the language after the opening backticks, e.g. ` ```r ` or ` ```bash `. Use ` ```text ` for output.

#### KB011 Page title missing or repeated

The level-one (`#`) heading is the page title. Without one the page is named after its file, and with two, screen reader users can't tell which is the main heading. Start the doc with one `#` heading, e.g. `# How to Access Posit Workbench`, and use `##` for its sections.

#### KB012 Not published

The site only publishes docs directly inside a section folder. Move the docs up into the section folder, or into a new section at the top of the repository.

#### KB013 Headings skip a level

Screen reader users move around a page by its headings, and a skipped level looks like missing content. Go down one level at a time, e.g. `##` then `###`, not `##` then `####`.

#### KB014 Link text doesn't say where it goes

Screen readers often list links on their own, where "click here" means nothing. Use the name of the page or what it does, e.g. `[request a Posit Workbench account](…)`.

#### KB015 Numbered file name

Numbers in a file name end up in the page's web address and navigation. Remove the number and set the position with `order:` in the document details instead.

#### KB016 HTML in a doc

HTML is harder to review and edit than Markdown, and some of it is removed when the site is built. Use Markdown instead where you can. `<br>` in tables and `<details>` are fine.

#### KB017 Unknown document detail

The site ignores details it doesn't recognise, which is often a misspelt name. Check the spelling against the list in "Document details" in this guide.
