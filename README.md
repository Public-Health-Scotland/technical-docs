# Technical Documentation and Guidance for Public Health Scotland (PHS)

An open-source repository of technical documentation for Public Health Scotland (PHS) staff in data and technical roles. This provides the back-end for the [PHS Data Science Knowledge Base Documentation Pages](https://public-health-scotland.github.io/knowledge-base/docs). As a core utility for our data and technical teams, we have made this repository public to allow for collaboration and contributions from the wider community. Supporting tools and templates are available to support this, see the [contributing guidance](CONTRIBUTING.md) for more detail.

## What's in this repository

Folders are the documentation's topics, and each Markdown file in them is a page on the site. Folders starting with a dot hold data the site uses, rather than pages:

| Folder | What it holds |
| --- | --- |
| `.courses` | The courses on the site's Develop pages, one file each |
| `.resources` | Textbooks and other guidance, one file each |
| `.pathways` | Introductions to the learning pathways. Their courses are listed from each course's level and tags |
| `.site` | The documentation menu, and what the home and Social pages show |
| `.github` | Templates and checks for this repository |

Some file browsers hide folders that start with a dot. They're always shown on GitHub.

To add a course or resource, copy `_template.yml` in its folder and follow the notes in it.
